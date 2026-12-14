# On-site testing

Step 4 of the [FS-90 field visit](https://ziontechgroup.com/zion-app-network/app-network-batch49-sept26.html).

[English](https://ziontechgroup.com/onsite-support-copilot/) · [Português](https://ziontechgroup.com/onsite-support-copilot/pt/) · [Español](https://ziontechgroup.com/onsite-support-copilot/es/) · [Français](https://ziontechgroup.com/onsite-support-copilot/fr/) · [Deutsch](https://ziontechgroup.com/onsite-support-copilot/de/)

The indicator lit up, but the first scan failed. The second attempt worked.

Review three checks, open the suggested decision, or reset the exercise. The page works locally in the browser. It sends no answers and makes no service booking, purchase or dispatch. Direct links connect all six steps in the selected language.

## Maintenance

The [shared renderer](https://github.com/Zion-support/zion-app-network/blob/main/scripts/render_field_visit.py) uses [localized cases](https://github.com/Zion-support/zion-app-network/blob/main/_data/field-visit.json). From the network repository, run `python3 scripts/render_field_visit.py --projects /path/to/staging` and copy the generated `onsite-support-copilot` files here. Repeat with `--check` to verify the staged files.

[Network links](ZION_APP_NETWORK.md) · [Zion Tech Group](https://ziontechgroup.com/en/) · [Plans](https://ziontechgroup.com/en/plans/) · [Free Discovery](https://ziontechgroup.com/en/discovery/#dq)
