# Donate CZ – ThePay

Add-on pluginu [Donate CZ](https://github.com/novlib/Donate-cz): platební brána **ThePay**. Do verze 1.0.7 byla brána součástí Donate CZ, od verze 1.0.8 je samostatný plugin.

## Instalace

- **Doporučeno:** v administraci WordPressu otevřete **Donate CZ → Nastavení → Platby → Add-ony** a klikněte na **Nainstalovat a aktivovat**. Donate CZ stáhne nejnovější vydání z tohoto repozitáře a před instalací ověří jeho podpis.
- **Ručně:** stáhněte `donate-cz-thepay-X.Y.Z.zip` z [vydání na GitHubu](https://github.com/novlib/donate-cz-thepay/releases) a nahrajte ho v Pluginy → Instalace pluginů → Nahrát plugin.
- Potřebuje **Donate CZ 1.0.8 nebo novější**, WordPress 6.4+ a PHP 8.1+.
- Klíče a nastavení brány zůstávají v Donate CZ (**Nastavení → Platby**). Při přechodu z Donate CZ 1.0.7 se nic nenastavuje znovu.
- Aktualizace nabízí WordPress v Nástěnka → Aktualizace. Balíček se před instalací ověřuje stejným klíčem jako Donate CZ.

## Nastavení brány

Platba kartou a online bankovním převodem přes **ThePay** (REST API). Plugin je napsaný podle oficiální specifikace OpenAPI (`docs/vendor/thepay/openapi.yaml`), ne podle SDK.

## 1. Údaje

1. Založte si účet v **demo administraci** (`https://demo.admin.thepay.eu/`) a pro ostrý provoz v administraci `https://admin.thepay.eu/`.
2. V sekci **Implementace** najdete **Merchant ID**, **ID projektu** a **heslo pro API**. Vložte je do **Donate CZ → Nastavení → Platby → ThePay** (testovací režim pluginu = demo ThePay), nebo je nastavte konstantami `DCZ_THEPAY_TEST_MERCHANT_ID`, `DCZ_THEPAY_TEST_PROJECT_ID`, `DCZ_THEPAY_TEST_PASSWORD` (a `…_LIVE_…`).
3. **Povolte IP adresu serveru.** ThePay přijímá volání API jen z povolených IP adres (sekce **Implementace**). Bez toho každé volání skončí chybou 403. Hvězdičku (`*`, povolení odkudkoli) používejte jen v demu.
4. **Přesné hodiny serveru.** Každý požadavek je podepsaný aktuálním časem (`SignatureDate`) a ThePay ho přijme jen s odchylkou nejvýše 20 sekund. Server musí mít čas synchronizovaný přes NTP. Jinak ThePay odpovídá chybou 401 (neplatný podpis).
5. V **Nastavení → Platby → Platební metody** přiřaďte bráně ThePay způsoby „Karta“ a „Online bankovní převod“.

## 2. Jak to funguje

- ID platby u ThePay (`uid`) je veřejné ID daru. Opakované založení stejné platby vrátí tutéž platbu.
- **Platební metody** plugin načítá z ThePay (`/methods`, mezipaměť 12 hodin) a podle jejich štítků je řadí do skupin: karta (`card`) a online bankovní převod (`bank_transfer` + `online`). Dárce na stránce ThePay může metodu změnit.
- **Notifikace** posílá ThePay jako GET na `https://vas-web.cz/wp-json/donate-cz/v1/webhook/thepay` (plugin adresu posílá s každou platbou, v administraci ji nastavovat nemusíte). Notifikace nic nedokazuje: plugin zkontroluje ID projektu a stav platby si vždy načte z ThePay. Návrat dárce na web stav nemění. Když notifikace nedorazí, ověří stav úloha „Kontrola nedokončených plateb“.
- **Refundace** (celá i částečná) z detailu daru. Plugin se nejdřív zeptá, kolik lze vrátit. Když metoda automatické vracení nepodporuje, vraťte peníze v administraci ThePay.
- **Měsíční dar:** první platba založí pravidelné předplatné (`subscription.type = regular`, nejkratší interval 28 dní) jen s metodou, která má štítek `recurring_payments`. Další platby strhává plugin přes endpoint v2. Výsledek přijde notifikací (odpověď 202 = čeká na potvrzení banky). Když ThePay oznámí, že další platby už nejsou možné (`recurring_payments_available = false`), plugin měsíční dar ukončí. Částku pravidelného předplatného nelze změnit: změna částky založí nový měsíční dar, který starý nahradí.
- Když ThePay u některého endpointu pošle hlavičku `Deprecated`, plugin to zapíše do logu (**Nástroje → Log**) jako varování. Znamená to, že plugin bude potřebovat aktualizaci.
- ThePay při údržbě odpovídá 503. Platbu pak nelze založit a dárce dostane obecnou chybu.

## Vývoj

Testy běží nad testovací podporou Donate CZ bez WordPressu. Vedle tohoto repozitáře musí být klon Donate CZ s nainstalovanými vývojovými závislostmi (`../Donate-cz`, nebo cesta v proměnné `DCZ_CORE_DIR`):

```
php ../Donate-cz/vendor/bin/phpunit
php ../Donate-cz/vendor/bin/phpcs
php bin/i18n.php missing
php bin/i18n.php compile
```

CI (`ci.yml`) testuje add-on proti větvi `main` Donate CZ a nejdřív ověří, že jádro má aspoň verzi 1.0.8 (API pro add-ony bran). Před sloučením nového vydání jádra do `main` jde workflow spustit ručně (Actions → CI → Run workflow) s volbou `core-ref`, například s větví vydání jádra. Vydání (`release.yml`) se testuje a podepisuje vždy proti `main`.

Vydání: zvyšte `Version:` v `donate-cz-thepay.php` a `DCZ_THEPAY_VERSION`, doplňte `CHANGELOG.md` a pushněte tag `vX.Y.Z`. Workflow `release.yml` balíček otestuje, sestaví, podepíše klíčem z prostředí `release` (tajemství `DCZ_SIGNING_SECRET_KEY`, stejné jako u Donate CZ) a vytvoří vydání se soubory `donate-cz-thepay-X.Y.Z.zip`, `.zip.sha256` a `.zip.sig`.

## Licence

GPL-2.0-or-later, viz `LICENSE`.
