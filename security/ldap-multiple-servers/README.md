# Multiple LDAP servers for failover

In this scenario, you set up Kafka with Confluent RBAC and an LDAP identity
provider that points at two LDAP servers. If the first LDAP server is
unavailable, Confluent Platform uses the next one.

To configure multiple LDAP servers, set the LDAP `address` to a space-separated
list of LDAP URLs:

```yaml
spec:
  services:
    mds:
      provider:
        ldap:
          address: ldaps://ldap.confluent.svc.cluster.local:636 ldaps://ldap.operator.svc.cluster.local:636
```

- The URLs are tried in order.
- All URLs must use the same scheme, either `ldaps://` or `ldap://`. Mixed
  lists are not supported.
- Multiple LDAP URLs require Confluent Platform 7.7 or later.
- CFK copies the list into `ldap.java.naming.provider.url` unchanged.
- The same format works for `spec.identityProvider.ldap.address` in the Kafka
  and KRaftController CRs.

For how Confluent Platform uses the list, see
[Configure multiple LDAP servers](https://docs.confluent.io/platform/current/kafka/configure-mds/ldap-auth-config.html#configure-multiple-ldap-servers).

This scenario uses:

- Two OpenLDAP servers, one in the `confluent` namespace and one in the
  `operator` namespace, both reached over LDAPS.
- MDS with LDAP for Confluent RBAC.
- An internal Kafka listener with SASL/PLAIN with LDAP, so Kafka client logins
  also go to the LDAP servers.
- No TLS on the Kafka listeners, to keep the scenario short. Use TLS in
  production.

Before continuing with the scenario, ensure that you have set up the
[prerequisites](https://github.com/confluentinc/confluent-kubernetes-examples/blob/master/README.md#prerequisites).

## Set the current tutorial directory

Set the tutorial directory for this tutorial under the directory you downloaded
the tutorial files:

```bash
export TUTORIAL_HOME=<Tutorial directory>/security/ldap-multiple-servers
```

## Deploy Confluent for Kubernetes

```bash
kubectl create namespace confluent
helm repo add confluentinc https://packages.confluent.io/helm
helm upgrade --install operator confluentinc/confluent-for-kubernetes --namespace confluent
```

Check that the Confluent for Kubernetes pod comes up and is running:

```bash
kubectl get pods --namespace confluent
```

## Deploy two LDAP servers

This repo includes a Helm chart for [OpenLDAP](https://github.com/osixia/docker-openldap).
The chart always names its Service `ldap`, so each LDAP server goes in its own
namespace. Both servers load the same users.

```bash
helm upgrade --install -f $TUTORIAL_HOME/../../assets/openldap/ldaps-rbac.yaml \
  test-ldap $TUTORIAL_HOME/../../assets/openldap --namespace confluent

helm upgrade --install -f $TUTORIAL_HOME/../../assets/openldap/ldaps-rbac.yaml \
  test-ldap $TUTORIAL_HOME/../../assets/openldap --namespace operator --create-namespace
```

Check that both LDAP servers are running:

```bash
kubectl get pods --namespace confluent
kubectl get pods --namespace operator
```

The test certificate in `ldaps-rbac.yaml` covers both
`ldap.confluent.svc.cluster.local` and `ldap.operator.svc.cluster.local`, so
the brokers' hostname check passes for both servers.

## Deploy configuration secrets

### LDAPS truststore

Both test LDAP servers use the same CA. Copy it from the chart's secret and
create the truststore secret:

```bash
kubectl get secret ldap-sslcerts --namespace confluent \
  -o jsonpath='{.data.ca\.crt}' | base64 --decode > /tmp/ldap-ca.pem

kubectl create secret generic ldaps-tls \
  --from-file=cacerts.pem=/tmp/ldap-ca.pem \
  --namespace confluent
```

If your LDAP servers are issued by different CAs, put all the CA certificates
in `cacerts.pem`.

### Credentials

```bash
kubectl create secret generic credential \
  --from-file=plain-interbroker.txt=$TUTORIAL_HOME/kafka-user.txt \
  --from-file=plain.txt=$TUTORIAL_HOME/kafka-user.txt \
  --from-file=ldap.txt=$TUTORIAL_HOME/ldap.txt \
  --namespace confluent
```

- `ldap.txt`: the user that MDS binds as to search the LDAP servers.
- `plain-interbroker.txt` and `plain.txt`: the `kafka` user that the brokers
  use on the LDAP listener.

### MDS token key pair and Kafka REST credentials

```bash
kubectl create secret generic mds-token \
  --from-file=mdsPublicKey.pem=$TUTORIAL_HOME/../../assets/certs/mds-publickey.txt \
  --from-file=mdsTokenKeyPair.pem=$TUTORIAL_HOME/../../assets/certs/mds-tokenkeypair.txt \
  --namespace confluent

kubectl create secret generic mds-client \
  --from-file=bearer.txt=$TUTORIAL_HOME/kafka-user.txt \
  --namespace confluent
```

## Deploy Confluent Platform

```bash
kubectl apply -f $TUTORIAL_HOME/confluent-platform.yaml
```

Wait until all `kraftcontroller` and `kafka` pods are running and ready:

```bash
kubectl get pods --namespace confluent --watch
```

## Check the broker configuration

Check that CFK passed the whole list to the brokers:

```bash
kubectl get configmap kafka-shared-config --namespace confluent \
  -o jsonpath='{.data.kafka\.properties}' | grep ldap.java.naming.provider.url
```

Expected output:

```
ldap.java.naming.provider.url=ldaps://ldap.confluent.svc.cluster.local:636 ldaps://ldap.operator.svc.cluster.local:636
```

## Log in through LDAP

Log in to MDS. MDS checks the password with an LDAP bind. The `cp-server`
image doesn't include `curl`, so start a helper pod for the HTTP calls:

```bash
kubectl run curl --image=curlimages/curl --namespace confluent --command -- sleep infinity
kubectl wait --for=condition=Ready pod/curl --namespace confluent

kubectl exec curl --namespace confluent -- \
  curl -s -o /dev/null -w "%{http_code}\n" -u kafka:kafka-secret \
  http://kafka.confluent.svc.cluster.local:8090/security/1.0/authenticate
```

Expected output: `200`.

Log in as a Kafka client over the LDAP listener:

```bash
kubectl exec -it kafka-0 -c kafka --namespace confluent -- bash

cat << EOF > /tmp/ldap-client.properties
sasl.jaas.config=org.apache.kafka.common.security.plain.PlainLoginModule required username="kafka" password="kafka-secret";
sasl.mechanism=PLAIN
security.protocol=SASL_PLAINTEXT
request.timeout.ms=60000
EOF

kafka-topics --bootstrap-server kafka.confluent.svc.cluster.local:9071 \
  --command-config /tmp/ldap-client.properties --list

exit
```

The command lists the topics without an authentication error.

## Stop the first LDAP server

```bash
kubectl scale statefulset ldap --replicas=0 --namespace confluent
```

Run the MDS and Kafka client logins from the previous section again. Both
succeed, now served by the LDAP server in the `operator` namespace.

Right after you stop the server, a login can take about 30 seconds, or
return HTTP `500` from MDS. The broker's open connections to the stopped
server fail at once, so it opens new ones, which try the first URL first. For
a short time after the server stops, its hostname still resolves because of
DNS caching, so a new connection waits for the LDAP connect timeout
(`ldap.com.sun.jndi.ldap.connect.timeout`, 30 seconds by default) before it
tries the second URL. You might see this more than once, especially with
several brokers. Run the login again until it succeeds.

To see the second LDAP server handle the logins, check its log for binds:

```bash
kubectl logs ldap-0 --namespace operator --since=5m | grep BIND
```

### Failover timing

In this scenario, once the stopped server's hostname no longer resolves, new
connections skip it at once. If an LDAP server is down but its hostname still
resolves, every new LDAP connection waits for the connect timeout before
Confluent Platform tries the next URL:

- Each login opens a new connection for its LDAP bind, so every login waits,
  not only the first one after the outage.
- The waits add up. With two such servers ahead of a working one and the
  default 30-second connect timeout, each new connection waits about 60
  seconds. MDS returns HTTP `500` after 30 seconds, and Kafka clients time out
  at their `request.timeout.ms` (30 seconds by default), so logins fail even
  though a working server is in the list.

Two timeouts control how long Confluent Platform waits for an LDAP server. Both
default to 30 seconds:

- `ldap.com.sun.jndi.ldap.connect.timeout`: the longest time to open a
  connection to an LDAP server. This is the wait described above. Lower it to
  fail over faster when a server can't be reached.
- `ldap.com.sun.jndi.ldap.read.timeout`: the longest time to wait for a
  response after the connection is open. It applies when a server accepts the
  connection but doesn't answer. Don't set it lower than your slowest LDAP
  search takes. If the broker log shows `LDAP response read timed out`, raise
  it.

Set them in `configOverrides`, in milliseconds:

```yaml
spec:
  configOverrides:
    server:
      - ldap.com.sun.jndi.ldap.connect.timeout=<milliseconds>
      - ldap.com.sun.jndi.ldap.read.timeout=<milliseconds>
```

## Start the first LDAP server again

```bash
kubectl scale statefulset ldap --replicas=1 --namespace confluent
```

New logins go back to the first server: each login's bind opens a new
connection and tries the URLs in order. Connections that the broker opened to
the second server during the outage stay open and keep serving user and group
searches. So after the first server is back, you see binds in its log and
searches in the second server's log.

## FIPS

If FIPS is enabled and you configure multiple LDAP URLs, also set
`ldap.fips.san.verification.fqdn` in `configOverrides`. See
[Configure multiple LDAP servers](https://docs.confluent.io/platform/current/kafka/configure-mds/ldap-auth-config.html#configure-multiple-ldap-servers).

## Tear down

```bash
kubectl delete pod curl --namespace confluent
kubectl delete -f $TUTORIAL_HOME/confluent-platform.yaml
kubectl delete secret credential mds-token mds-client ldaps-tls --namespace confluent
helm delete test-ldap --namespace confluent
helm delete test-ldap --namespace operator
helm delete operator --namespace confluent
kubectl delete pvc ldap-data-ldap-0 ldap-config-ldap-0 --namespace confluent
kubectl delete pvc ldap-data-ldap-0 ldap-config-ldap-0 --namespace operator
rm /tmp/ldap-ca.pem
```

`helm delete` doesn't remove the LDAP servers' volumes, so the `kubectl delete pvc`
commands remove them. If you created the `operator` namespace only for this
tutorial, delete it too:

```bash
kubectl delete namespace operator
```
