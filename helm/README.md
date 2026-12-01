# mailfrom-milter

The Helm chart of the sender alignment milter of [YariloMail](https://yarilomail.org).
It refuses a message whose `From:` header domain does not match the domain of
the SMTP envelope sender (`MAIL FROM`), before the DKIM signer could sign a
forged `From:`.

## Install

The [repository README](https://github.com/yarilomail/mailfrom-milter#readme)
covers the chart values and the Postfix side. Then:

```sh
helm install mailfrom-milter oci://ghcr.io/yarilomail/charts/mailfrom-milter \
  --version <version> -n mail -f my-values.yaml
```

## Verify the chart

Each released chart is signed with a keyless cosign signature issued to the
release workflow of this repository:

```sh
cosign verify ghcr.io/yarilomail/charts/mailfrom-milter:<version> \
  --certificate-identity https://github.com/yarilomail/mailfrom-milter/.github/workflows/ci.yaml@refs/heads/main \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

## License

AGPL-3.0.
