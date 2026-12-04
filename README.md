# splunk-appinspect-action

Reusable workflow that builds a Splunk add-on with `ucc-gen`, packages it with `slim`, and runs Splunk AppInspect.

Callers need `package/default/app.conf` (with `id` and `version` settings) and `package/app.manifest`.

```yaml
jobs:
  appinspect:
    uses: diogofgm/splunk-appinspect-action/.github/workflows/splunk-appinspect-action.yaml@<tag>
    with:
      # Both inputs are optional.
      ucc_gen_version: "5.10.2"
      python_version: "3.13"
```

`python_version` defaults to 3.13. Existing callers that omit it keep the same inputs as before. Use a version from 3.10 through 3.13. `ubuntu-latest` (Ubuntu 26.04) has no Python 3.9 build, and `splunk-packaging-toolkit` 1.2.8 does not install on Python 3.14 or newer.

The `package/` directory in this repository is a minimal add-on used by `.github/workflows/test-sample-app.yml`. It is not part of the workflow callers install.
