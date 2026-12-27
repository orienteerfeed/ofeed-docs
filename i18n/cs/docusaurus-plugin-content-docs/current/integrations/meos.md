---
sidebar_position: 4
---

# MeOS

<img src="/img/logos/meos.png" alt="MeOS logo" width="150" />

Je možné nahrávat startovky a výsledky pomocí `MeOS Online Protocolu XML 2.0 (MOP)`. Stačí jednoduše nastavit:

1. Vygeneruj heslo v kartě `Heslo akce`
2. V kartě `Nastavení aplikací` jdi do záložky `MeOS` a klikni na tlačítko `Generovat vazbu`
   ![Generate binding](/img/tutorials/meos/meos_client_generate_binding.png)
   ![Generated binding](/img/tutorials/meos/meos_client_generated_binding.png)

3. V **MeOSu** přejdi do záložky `Services` a vyber `Results Online`
   ![Services](/img/tutorials/meos/meos_services.png)

4. Nastav dle screenshotu (hodnoty ze záložky `MeOS` v kartě `Nastavení aplikací`)
   ![Service setup](/img/tutorials/meos/meos_service_setup.png)

   :::tip
   Nezapomeň zaškrtnout checkbox `Send all punches after card readout`, který pošle do `OFeedu` mezičasy a umožní jejich analýzu.
   :::

5. Ulož nastavení a službu spusť
   ![Service running](/img/tutorials/meos/meos_service_running.png)

:::tip
Pokud používáš MeOS Online Protocol a máš stabilní připojení k internetu, můžeš zkusit nastavit interval exportu na 0 (nechat prázdné). MeOS pak bude závod aktualizovat okamžitě, jakmile detekuje změnu dat.
:::

## Stahování změn z OFeedu (MIP)

Změny provedené v `OFeedu` (např. ve webové aplikaci nebo na startu přes [OChecklist](./ochecklist.md)) je možné stahovat zpět do **MeOSu** pomocí `MeOS Input Protocolu (MIP)`. MeOS se pravidelně dotazuje `OFeedu` a změny propisuje k závodníkům.

Přenášené změny:

- noví závodníci
- změna kategorie
- jméno, příjmení, národnost, oddíl
- čip a startovní číslo
- status (`DNS`, `DNF`, `DQ`, …)

Závodníci označení v `OFeedu` jako odstartovaní se posílají jako ražení na kontrole s kódem `0` (podle čipu, případně startovního čísla, pokud čip nemají).

:::info
Posílají se jen změny, které nepřišly z MeOSu, takže data nahraná přes MOP se nevracejí zpět.
:::

Nastavení:

1. Vytvoř vazbu podle postupu výše (kroky 1 a 2). MIP používá stejné ID závodu a heslo jako MOP.
2. V **MeOSu** přejdi do záložky `Services` a vyber `Remote Input`
3. Vyplň:
   - `URL` – hodnota `MIP URL` ze záložky `MeOS` v kartě `Nastavení aplikací`
   - `Type` – `MeOS Input Protocol (MIP)`
   - `Competition ID number` – ID závodu z vazby
   - `Password` – heslo akce
   - `Time interval (seconds)` – jak často se MeOS `OFeedu` ptá, např. `15`
4. Pokud chceš zakládat nové závodníky přihlášené v `OFeedu`, zaškrtni `Allow Entry` a nastav `Who may enter` a `To what classes`. Bez toho MeOS jen aktualizuje stávající závodníky.
5. Ulož nastavení a službu spusť

:::tip
Aby se startovní ražení z `OFeedu` v MeOSu bralo jako kontrola (check), přidej v `Control Mapping` kód `0` s funkcí `Check`.
:::
