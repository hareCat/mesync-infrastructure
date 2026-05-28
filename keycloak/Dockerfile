FROM quay.io/keycloak/keycloak:26.5.2 as builder
USER root
COPY --chown=keycloak:keycloak --chmod=644 ./providers/keycloak-russian-providers-26.5.0.1.jar \
  /opt/keycloak/providers/keycloak-russian-providers.jar
USER keycloak
RUN /opt/keycloak/bin/kc.sh build

FROM quay.io/keycloak/keycloak:26.5.2
COPY --from=builder /opt/keycloak/ /opt/keycloak/
