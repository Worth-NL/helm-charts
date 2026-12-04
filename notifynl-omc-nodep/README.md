# notifynl-omc-nodep

![Version: 0.18.3](https://img.shields.io/badge/Version-0.18.3-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 2.4.3](https://img.shields.io/badge/AppVersion-2.4.3-informational?style=flat-square)

Chart to deploy the NotifyNL OMC application.

## Maintainers

| Name | Email | Url |
| ---- | ------ | --- |
| Pier-Angelo Gaetani | <pgaetani@worth.systems> |  |

## Requirements

Kubernetes: `>=1.26.6`

## Upgrading

Only releases that may need changes to your values are listed, newest first.

### 0.17.x → 0.18.0

`values.schema.json` is stricter. Values that used to be ignored, or accepted unchecked, now stop
`helm install` / `helm upgrade` / `helm template` with an error naming the offending key, for example:

```
- at '': additional properties 'nodeselector' not allowed
- at '/image/tag': '2.4.1@sha256:…' does not match pattern …
```

Before upgrading, check the values your release actually uses, including values stored by earlier
upgrades (`--reuse-values` / `--reset-then-reuse-values` validate those too):

```
helm get values <release> -n <namespace>
```

Then fix anything below that applies:

- **Unknown top-level keys are rejected.** Allowed: `nameOverride`, `fullnameOverride`, `image`, `ingress`,
  `app`, `service`, `settings`, `nodeSelector`, `tolerations`, `affinity`, `extraEnvVars`, plus `global` and
  `enabled` for umbrella charts that pass them in. Any other key was never read by this chart: remove it.
- **Unknown keys under `image` and `app` are rejected.** A common one is `image.registry`, carried over from the
  `notifynl-omc` chart and silently ignored here: put the registry in `image.repository` instead
  (e.g. `myregistry.example.com/worthnl/notifynl-omc`).
- **`image.tag` must be a plain tag.** If you pinned a digest as `tag: <version>@sha256:…`, move the digest to
  the new `image.digest` (see below).
- **`image.tag` must be a string.** Quote numeric-looking tags (`tag: "2.5"`, not `tag: 2.5`, which YAML reads
  as a number), and use `--set-string image.tag=…` instead of `--set` for such tags.
- **`image.pullPolicy`** must be `Always`, `IfNotPresent` or `Never` (exact casing), or left empty.
- **`app.podLabels` values** must be strings: quote `"true"` / `"1"`. **`app.port`** must be an integer, and
  **`app.extraEnvSecrets` / `app.extraEnvConfigMaps`** lists of non-empty names.

New in this release (optional; nothing changes unless you set them):

```yaml
image:
  tag: "2.4.1"
  # Pulled as repository:tag@digest. The digest decides what runs; the tag stays in the version label.
  # Update both together. Get it with: docker buildx imagetools inspect docker.io/worthnl/notifynl-omc:2.4.1
  digest: sha256:<64 hex characters>

# Pod scheduling, e.g. to keep OMC off an AKS system node pool.
nodeSelector:
  kubernetes.azure.com/mode: user
tolerations: []
affinity: {}

# Extra container environment variables, without creating a ConfigMap first. They take precedence over
# the chart's own settings. Values must be strings; use valueFrom.secretKeyRef for secrets.
extraEnvVars:
  - name: SOME_SETTING
    value: "false"
  - name: SOME_SECRET
    valueFrom:
      secretKeyRef:
        name: my-secret
        key: some-key
```

When this chart is used as a dependency, nest these under the dependency's name or alias.

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| affinity | object | `{}` | Affinity rules for the OMC pod (nodeAffinity, podAffinity, podAntiAffinity) |
| app.extraEnvConfigMaps | list | `[]` | List of k8s configMap resource names to be loaded as additional environment variables in deployment |
| app.extraEnvSecrets | list | `[]` | List of k8s secret resource names to be loaded as additional environment variables in deployment |
| app.podLabels | object | `{}` |  |
| app.port | int | `5270` |  |
| app.resources.limits.cpu | string | `"500m"` |  |
| app.resources.limits.memory | string | `"512Mi"` |  |
| app.resources.requests.cpu | string | `"250m"` |  |
| app.resources.requests.memory | string | `"128Mi"` |  |
| extraEnvVars | list | `[]` | Extra environment variables for the OMC container, as Kubernetes EnvVar entries (`name` plus `value` or `valueFrom`). They take precedence over the chart's own ConfigMap/Secret and over app.extraEnvConfigMaps/app.extraEnvSecrets. `value` must be a string (quote "true"/"5") and ends up in plain text in the Deployment and the Helm release: use `valueFrom.secretKeyRef` for secrets |
| fullnameOverride | string | `nil` |  |
| image.digest | string | `""` | Image digest to pin, e.g. "sha256:4f1c..." (without "@"). When set, the image is pulled as repository:tag@digest, so the digest decides what runs and the tag is informational only: update both together. An upgrade that reuses earlier values and only overrides image.tag keeps running the old digest |
| image.pullPolicy | string | `"IfNotPresent"` |  |
| image.repository | string | `"docker.io/worthnl/notifynl-omc"` |  |
| image.tag | string | `"2.4.3"` |  |
| ingress.annotations | object | `{}` |  |
| ingress.enabled | bool | `false` |  |
| ingress.hostname | string | `nil` |  |
| ingress.ingressClass | string | `nil` |  |
| ingress.tls.enabled | bool | `false` |  |
| ingress.tls.secret | string | `nil` |  |
| nameOverride | string | `nil` |  |
| nodeSelector | object | `{}` | Node labels the OMC pod must be scheduled on, e.g. `kubernetes.azure.com/mode: user` to keep it off an AKS system pool. Values must be strings |
| service.port | int | `80` |  |
| service.type | string | `"ClusterIP"` |  |
| settings.aspnetcore.environment | string | `"Production"` | Defines in which mode (environment) the OMC application is running. settings.brp.useTestAddress only applies when this is not Production |
| settings.brp.baseUrl | string | `nil` | Base URL of the BRP (Haal Centraal) API gateway |
| settings.brp.clientCert.pem.path | string | `""` | Absolute path to the PEM-encoded client certificate used for mutual TLS (mTLS) authentication |
| settings.brp.clientKey.pem.path | string | `""` | Absolute path to the PEM-encoded private key corresponding to the BRP client certificate |
| settings.brp.useTestAddress | bool | `false` | For test environments without a BRP connection: BRP is not called and every Berichtenbox letter goes to the Worth Systems test address. Only applied when settings.aspnetcore.environment is not Production (e.g. Test); with Production it is always switched off |
| settings.dashboard.enabled | bool | `false` | Serves the status dashboard (/status, /status/flow) and its APIs, including the live trace stream. They have no authentication, so keep this off unless the environment needs it. Images before OMC 2.4.2 must also be built with BUILD_DASHBOARD=true |
| settings.keycloak.authServerUrl | string | `nil` | Base URL of the Keycloak authorization server used to obtain access tokens for BRP |
| settings.keycloak.clientId | string | `""` | Client identifier registered in Keycloak for OMC BRP access |
| settings.keycloak.clientSecret | string | `""` | Client secret used for OAuth2 token exchange with Keycloak |
| settings.keycloak.tokenExchangeAudience | string | `""` | Audience value used during OAuth2 token exchange. Must match the audience expected by the BRP (Haal Centraal) API |
| settings.kto.auth.jwt.clientId | string | `""` | The client identifier used for authentication with the KTO service |
| settings.kto.auth.jwt.issuer | string | `""` | The URL of the authentication provider issuing JWT tokens |
| settings.kto.auth.jwt.scope | string | `""` | Defines the scope of permissions for the generated JWT token |
| settings.kto.auth.jwt.secret | string | `""` | The secret key used for signing JWT tokens for authentication |
| settings.kto.caseTypeSettings | string | `nil` |  |
| settings.kto.url | string | `nil` | The API endpoint for submitting case data to KTO |
| settings.mijnOverheid.auth.clientId | string | `""` | Client identifier registered for OAuth2 authentication with MijnOverheid |
| settings.mijnOverheid.auth.secret | string | `""` | Client secret used for OAuth2 token exchange with MijnOverheid |
| settings.mijnOverheid.auth.token.endpoint | string | `nil` | Token endpoint URL used to obtain OAuth2 access tokens for MijnOverheid |
| settings.mijnOverheid.webhook.url | string | `nil` | Webhook URL that ZGW CloudEvents are forwarded to on MijnOverheid's side |
| settings.notify.api.baseUrl | string | `"https://api.notifynl.nl"` |  |
| settings.notify.api.key | string | `nil` |  |
| settings.notify.messageBoxLetter.withoutCoverLetter | bool | `false` | **WARNING: Setting this to true will skip retrieving the proper address from the BRP and discards all information on the original bericht, in favor of blindly sending PDFs to the printstraat hoping they go to the right address. This skips all WMEBV compliancy checks OMC usually carries out. OMC cannot be held responsible for wrongly delivered letters and/or incorrect contactmomenten being generated if this setting is enabled since the address on the letters is out of its control.** Sends the Berichtenbox letter for a bericht with attachments as the attachment PDF itself, without an oplegbrief, through the precompiled letter endpoint of Notify NL (BERICHTENBOX_BRIEF_ZONDER_OPLEGBRIEF, OMC 2.4.2 and later). A bericht without attachments then gets no letter, but a failed klantcontact for manual follow-up. Off by default. |
| settings.notify.templateId.decisionMade | string | `nil` | Should be generated per specific business use case from "Notify NL" Admin Portal |
| settings.notify.templateId.email.messageBox | string | `nil` | Should be generated per specific business use case from "Notify NL" Admin Portal. MOBB/Berichtenbox digitale-post fallback only - no SMS equivalent exists. |
| settings.notify.templateId.email.messageReceived | string | `nil` | Should be generated per specific business use case from "Notify NL" Admin Portal |
| settings.notify.templateId.email.productCreated | string | `nil` | Should be generated per specific business use case from "Notify NL" Admin Portal. Product created (Open Product) scenario only - e-mail only, no SMS or letter equivalent exists. |
| settings.notify.templateId.email.taskAssigned | string | `nil` | Should be generated per specific business use case from "Notify NL" Admin Portal |
| settings.notify.templateId.email.zaakClose | string | `nil` | Should be generated per specific business use case from "Notify NL" Admin Portal |
| settings.notify.templateId.email.zaakCreate | string | `nil` | Should be generated per specific business use case from "Notify NL" Admin Portal |
| settings.notify.templateId.email.zaakUpdate | string | `nil` | Should be generated per specific business use case from "Notify NL" Admin Portal |
| settings.notify.templateId.letter.messageBox | string | `nil` | Should be generated per specific business use case from "Notify NL" Admin Portal. MOBB/Berichtenbox postal-letter fallback. |
| settings.notify.templateId.letter.messageReceived | string | `nil` | Should be generated per specific business use case from "Notify NL" Admin Portal. Letter (postal) variant. |
| settings.notify.templateId.letter.taskAssigned | string | `nil` | Should be generated per specific business use case from "Notify NL" Admin Portal. Letter (postal) variant. |
| settings.notify.templateId.letter.zaakClose | string | `nil` | Should be generated per specific business use case from "Notify NL" Admin Portal. Letter (postal) variant. |
| settings.notify.templateId.letter.zaakCreate | string | `nil` | Should be generated per specific business use case from "Notify NL" Admin Portal. Letter (postal) variant. |
| settings.notify.templateId.letter.zaakUpdate | string | `nil` | Should be generated per specific business use case from "Notify NL" Admin Portal. Letter (postal) variant. |
| settings.notify.templateId.sms.<<.messageBox | string | `nil` | Should be generated per specific business use case from "Notify NL" Admin Portal. MOBB/Berichtenbox digitale-post fallback only - no SMS equivalent exists. |
| settings.notify.templateId.sms.<<.messageReceived | string | `nil` | Should be generated per specific business use case from "Notify NL" Admin Portal |
| settings.notify.templateId.sms.<<.productCreated | string | `nil` | Should be generated per specific business use case from "Notify NL" Admin Portal. Product created (Open Product) scenario only - e-mail only, no SMS or letter equivalent exists. |
| settings.notify.templateId.sms.<<.taskAssigned | string | `nil` | Should be generated per specific business use case from "Notify NL" Admin Portal |
| settings.notify.templateId.sms.<<.zaakClose | string | `nil` | Should be generated per specific business use case from "Notify NL" Admin Portal |
| settings.notify.templateId.sms.<<.zaakCreate | string | `nil` | Should be generated per specific business use case from "Notify NL" Admin Portal |
| settings.notify.templateId.sms.<<.zaakUpdate | string | `nil` | Should be generated per specific business use case from "Notify NL" Admin Portal |
| settings.omc.actor.id | string | `nil` | Required. The UUID of the actor registered in "OpenKlant" that every klantcontact OMC creates is linked to, so it has to be a real actor rather than any valid UUID |
| settings.omc.auth.jwt.audience | string | `nil` |  |
| settings.omc.auth.jwt.expiresInMin | int | `60` | The OMC JWT tokens are generated by OMC and authorized by Open services. New JWT token has to be generated manually |
| settings.omc.auth.jwt.issuer | string | `nil` | Something identifying Notify NL (OMC Web API) service (it will be used internally) - The OMC is the issuer |
| settings.omc.auth.jwt.secret | string | `nil` | For security reasons it should be at least 64 bytes long |
| settings.omc.auth.jwt.userId | string | `nil` | The OMC JWT tokens are generated by OMC and authorized by Open services. New JWT token has to be generated manually |
| settings.omc.auth.jwt.userName | string | `nil` | The OMC JWT tokens are generated by OMC and authorized by Open services. New JWT token has to be generated manually |
| settings.omc.context.path | string | `""` |  |
| settings.omc.feature.workflow.version | int | `2` |  |
| settings.sentry.dsn | string | `"https://5cfe508231898da382bc22bc2c164488@o4507152178741248.ingest.de.sentry.io/4507152246112336"` | It points out to the Sentry project configured to store captured events from the app (messages, exceptions) |
| settings.sentry.environment | string | `nil` | It's the identifier used by Sentry external logging system to distinguish instance and mode of the application (it can contains name of the company, or specific environment: prod, acc, dev, test...) |
| settings.zgw.auth.jwt.expiresInMin | int | `60` | This JWT token will be generated from secret, and other JWT claims, configured from UI of OpenZaak Web API service. Identical details (secret, iss, aud, exp, etc) as in Open services needs to be used here |
| settings.zgw.auth.jwt.issuer | string | `nil` | Something identifying "OpenZaak" / "OpenKlant" / "OpenNotificatie" Web API services (token is shared between of them) |
| settings.zgw.auth.jwt.secret | string | `nil` | Internal implementation of Open services is regulating this, however it's better to use something longer as well |
| settings.zgw.auth.jwt.userId | string | `nil` | This JWT token will be generated from secret, and other JWT claims, configured from UI of OpenZaak Web API service. Identical details (secret, iss, aud, exp, etc) as in Open services needs to be used here |
| settings.zgw.auth.jwt.userName | string | `nil` | This JWT token will be generated from secret, and other JWT claims, configured from UI of OpenZaak Web API service. Identical details (secret, iss, aud, exp, etc) as in Open services needs to be used here |
| settings.zgw.auth.key.objectTypen | string | `nil` | It needs to be generated from "ObjectTypen" Web API service UI |
| settings.zgw.auth.key.objecten | string | `nil` | It needs to be generated from "Objecten" Web API service UI |
| settings.zgw.auth.key.openklant | string | `nil` | It needs to be generated for OMC Workflow v2 and above from "OpenKlant" 2.0 Web API service UI |
| settings.zgw.auth.key.openproducten | string | `nil` | It needs to be generated from "Open Producten" Web API service UI. Required only if the Product created (Open Product) scenario is used. |
| settings.zgw.auth.key.openvtb | string | `nil` | It needs to be generated from "Open VTB" Web API service UI. Required only if the MOBB/Berichtenbox scenario is used. |
| settings.zgw.endpoint.besluiten | string | `nil` | You have to use the domain part from URLs where you are hosting the dedicated Open services, without slash at the end |
| settings.zgw.endpoint.contactMomenten | string | `nil` | You have to use the domain part from URLs where you are hosting the dedicated Open services, without slash at the end |
| settings.zgw.endpoint.documenten | string | `nil` | You have to use the domain part from URLs where you are hosting the dedicated Open services, without slash at the end. MOBB fetches real attachment content from here. |
| settings.zgw.endpoint.objectTypen | string | `nil` | You have to use the domain part from URLs where you are hosting the dedicated Open services, without slash at the end |
| settings.zgw.endpoint.objecten | string | `nil` | You have to use the domain part from URLs where you are hosting the dedicated Open services, without slash at the end |
| settings.zgw.endpoint.openKlant | string | `nil` | You have to use the domain part from URLs where you are hosting the dedicated Open services, without slash at the end |
| settings.zgw.endpoint.openNotificaties | string | `nil` | You have to use the domain part from URLs where you are hosting the dedicated Open services, without slash at the end |
| settings.zgw.endpoint.openProducten | string | `nil` | Base URL of the "Open Producten" API including its path (e.g. "https://openproduct.example.com/producten/api/v1"), without slash at the end. Required only if the Product created (Open Product) scenario is used. |
| settings.zgw.endpoint.openVtb | string | `nil` | You have to use the domain part from URLs where you are hosting the dedicated Open services, without slash at the end. Required only if the MOBB/Berichtenbox scenario is used. |
| settings.zgw.endpoint.openZaak | string | `nil` | You have to use the domain part from URLs where you are hosting the dedicated Open services, without slash at the end |
| settings.zgw.urn | string | `nil` | Urn identifying this OMC instance (OIN/RSIN) as the source of outgoing CloudEvents, e.g. "urn:nld:oin:{OIN}:{applicatie}" |
| settings.zgw.variable.objectType.decisionInfoObjectType.uuids | string | `nil` | Is provided by the user based on "informatieobjecttype" from "informatieobject" retrieved from "OpenZaak" Web API service when querying "besluiten" |
| settings.zgw.variable.objectType.ktoObjectType.uuid | string | `nil` |  |
| settings.zgw.variable.objectType.messageObjectType.uuid | string | `nil` | Is provided by the user based on "objectType" from "kenmerken" from the initial notification received from "Notificaties" Web API service |
| settings.zgw.variable.objectType.messageObjectType.version | int | `2` | It can be taken from "version" value set in "ObjectTypen" Web API service |
| settings.zgw.variable.objectType.printObjectType.uuid | string | `nil` | Is provided by the user based on "objectType" from "kenmerken" from the initial notification received from "Notificaties" Web API service. Required only if the print (printstraat) scenario is used. |
| settings.zgw.variable.objectType.taskObjectType.uuid | string | `nil` | Is provided by the user based on "objectType" from "kenmerken" from the initial notification received from "Notificaties" Web API service |
| settings.zgw.whitelist.decisionMade.ids | string | `"*"` | Is provided by the user based on "Identificatie" property of case type retrieved from case URI ("zaak") from "OpenZaak" Web API service |
| settings.zgw.whitelist.message.allowed | bool | `true` | Is provided by the user |
| settings.zgw.whitelist.print.allowed | bool | `false` | Is provided by the user. Off by default: enabling it lets any object of the print objecttype be printed and posted, so it should be switched on deliberately per environment |
| settings.zgw.whitelist.productCreate.ids | string | `"*"` | Is provided by the user based on the "code" of the product type ("producttype.code") retrieved from the product ("Open Producten" Web API service), e.g. "PARKEERVERGUNNING-A". These are not case type identifications. |
| settings.zgw.whitelist.taskAssigned.ids | string | `"*"` | Is provided by the user based on "Identificatie" property of case type retrieved from case URI ("zaak") from "OpenZaak" Web API service |
| settings.zgw.whitelist.vtbMessage.types | string | `"*"` | Is provided by the user based on the CloudEvent "type" received from "Open VTB" Web API service |
| settings.zgw.whitelist.zaakClose.ids | string | `"*"` | Is provided by the user based on "Identificatie" property of case type retrieved from case URI ("zaak") from "OpenZaak" Web API service |
| settings.zgw.whitelist.zaakCreate.ids | string | `"*"` | Is provided by the user based on "Identificatie" property of case type retrieved from case URI ("zaak") from "OpenZaak" Web API service |
| settings.zgw.whitelist.zaakUpdate.ids | string | `"*"` | Is provided by the user based on "Identificatie" property of case type retrieved from case URI ("zaak") from "OpenZaak" Web API service |
| tolerations | list | `[]` | Tolerations for the OMC pod, e.g. to allow scheduling on a tainted node pool |

----------------------------------------------
Autogenerated from chart metadata using [helm-docs v1.14.2](https://github.com/norwoodj/helm-docs/releases/v1.14.2)
