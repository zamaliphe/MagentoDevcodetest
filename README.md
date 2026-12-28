# MagentoDevcodetest

A small set of Magento 2 modules written in January 2021 as a development code test. Sample code, not production code.

**Zam_Cli** - console commands
- `bin/magento greeting` prints a greeting.
- `bin/magento check-active` prints every enabled module, read from Magento's ModuleList.

**Zam_PdpQty** - product page quantity
- Overrides the product view layout and the add-to-cart template.
- Adds a Knockout UI component for the plus/minus quantity buttons, wired in through RequireJS.

**Zam_SearchOb** - a customer observer
- On the layout event, adds a logged-out stylesheet when the customer is not logged in.

**Install**
Copy the `Zam` directory into `app/code/`, then run `bin/magento module:enable Zam_Cli Zam_PdpQty Zam_SearchOb`, `setup:upgrade` and `cache:flush`.

**Notes**
The repository has no composer.json and no Magento version constraint, so it cannot be pinned to a Magento version beyond Magento 2. It was written in January 2021.
