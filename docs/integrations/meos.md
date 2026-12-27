---
sidebar_position: 4
---

# MeOS

<img src="/img/logos/meos.png" alt="MeOS logo" width="150" />

You can upload start lists and results using `MeOS Online Protocol XML 2.0 (MOP)`. Simply configure:

1. Generate a password in the `Event Password` card
2. In the `Configuration of apps` card, go to the `MeOS` tab and click the `Generate Binding` button
   ![Generate binding](/img/tutorials/meos/meos_client_generate_binding.png)
   ![Generated binding](/img/tutorials/meos/meos_client_generated_binding.png)

3. In **MeOS**, go to the `Services` tab and select `Results Online`
   ![Services](/img/tutorials/meos/meos_services.png)

4. Configure according to the screenshot (values from the `MeOS` section in the `Configuration of apps` card)
   ![Service setup](/img/tutorials/meos/meos_service_setup.png)

   :::tip
   Do not forget to tick the `Send all punches after card readout` checkbox, which enables split times visualization and analysis in `OFeed`.
   :::

5. Save the settings and start the service
   ![Service running](/img/tutorials/meos/meos_service_running.png)

   :::tip
   If you use MeOS Online Protocol and you have a stable internet connection, you can try to set the export interval to 0 (leave blank). MeOS will then update the competition as soon as a data change is detected.
   :::

## Downloading changes from OFeed (MIP)

Changes made in `OFeed` (e.g. in the web app or via [OChecklist](./ochecklist.md) at the start) can be downloaded back to **MeOS** using `MeOS Input Protocol (MIP)`. MeOS periodically polls `OFeed` and applies the changes to competitors.

Transferred changes:

- new competitors
- class change
- first name, last name, nationality, club
- SI card and bib number
- status (`DNS`, `DNF`, `DQ`, …)

Competitors marked as started in `OFeed` are sent as a punch with control code `0` (by SI card, or bib number if there is no card).

:::info
Only changes that did not come from MeOS itself are sent, so data uploaded via MOP does not bounce back.
:::

Setup:

1. Create the binding as described above (steps 1 and 2). MIP uses the same competition ID and password as MOP.
2. In **MeOS**, go to the `Services` tab and select `Remote Input`
3. Fill in:
   - `URL` – the `MIP URL` value from the `MeOS` tab in the `Configuration of apps` card
   - `Type` – `MeOS Input Protocol (MIP)`
   - `Competition ID number` – the competition ID from the binding
   - `Password` – the event password
   - `Time interval (seconds)` – how often MeOS polls `OFeed`, e.g. `15`
4. To create new competitors entered in `OFeed`, tick `Allow Entry` and choose `Who may enter` and `To what classes`. Without it, MeOS only updates existing competitors.
5. Save the settings and start the service

:::tip
To register the start punch from `OFeed` as a check punch in MeOS, add `Control Mapping` for code `0` with function `Check`.
:::
