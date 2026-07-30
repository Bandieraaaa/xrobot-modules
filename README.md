# Bandieraaaa XRobot Modules

Private XRobot module index for the `Bandieraaaa` organization.

## Add A Module

```bash
xrobot_src_man add-index \
  https://github.com/Bandieraaaa/YourModule.git \
  --index index.yaml
```

Commit and push the updated `index.yaml` normally.

## Use This Source

Clone this repository locally, then add its `index.yaml` to a project's source
configuration:

```bash
gh repo clone Bandieraaaa/xrobot-modules

xrobot_src_man create-sources --output Modules/sources.yaml
xrobot_src_man add-source \
  /absolute/path/to/xrobot-modules/index.yaml \
  --priority 0 \
  --sources Modules/sources.yaml
```

Add and fetch a module with the XRobot CLI:

```bash
xrobot_add_mod Bandieraaaa/TestModule@main
xrobot_init_mod
```

Source lookup commands use the project's `Modules/sources.yaml`:

```bash
xrobot_src_man list
xrobot_src_man get Bandieraaaa/TestModule
xrobot_src_man find Bandieraaaa/TestModule
```
