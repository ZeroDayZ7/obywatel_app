> [🇬🇧 English](README.md) | 🇵🇱 **Polski**

# Obywatel Plus (Obywatel+)

> **Status: Rekalibracja architektury (Zmiana paradygmatu v2)**  
> Projekt przechodzi obecnie gruntowną rekalibrację koncepcyjną i architektoniczną — ewoluując z klasycznego klienta e-administracji w **Obywatelski System Operacyjny Na Żądanie (On-Demand Civic OS)** oparty na **płynnej demokracji**, **modułowej suwerenności** oraz **modelu usługowym bez przymusowych danin (Pre-paid vs. Abonament)**.

<p align="center">
  <img src="docs/media/Arch-v3.png" alt="Opis obrazka" width="80%">
</p>

**Otwartoźródłowy, wieloplatformowy system obywatelski (Civic OS)** zaprojektowany do zarządzania cyfrową tożsamością, szyfrowanej komunikacji, płynnego delegowania głosów oraz przejrzystych usług publicznych opartych na realnym wyborze obywatela.

## Główny paradygmat: Państwo Usługowe (Model Zero Danin)

Tradycyjne zarządzanie państwem opiera się na odgórnych, sztywnych daninach oderwanych od faktycznego korzystania z usług. **Obywatel+** redefiniuje relację obywatel–państwo wokół czterech fundamentów:

- **Wspólny rdzeń infrastrukturalny** – solidarne finansowanie niepodlegających negocjacjom filarów państwa (obronność, infrastruktura krytyczna, ratownictwo, wymiar sprawiedliwości).
- **Płynna demokracja i bezpośredni mandat** – ciągłe, odwoływalne delegowanie głosu w sprawach legislacyjnych i budżetowych — koniec z oddawaniem głosu w ciemno na cztery lata.
- **Dwutorowy model taryfowy (Abonament vs. Pre-paid)** – obywatel sam wybiera sposób korzystania z usług komunalnych i publicznych spoza rdzenia:
  - _Ścieżka Abonamentowa (Full-Service):_ Wygodna obsługa „pod nos” w zamian za stałą, przewidywalną opłatę.
  - _Ścieżka Pre-paid / Pay-As-You-Go (Niezależność bez długu):_ Zero stałych rachunków i administracyjnego zadłużenia — płacisz wyłącznie w momencie realnego zapotrzebowania (np. przedpłacone worki/żetony z kodami QR rozliczane w punkcie odbioru).
- **Roczne deklaracje celowe (Opt-In)** – świadome, coroczne deklarowanie wsparcia dla instytucji światopoglądowych, kulturalnych czy mediów publicznych zamiast przymusowego haraczu.

## Funkcjonalności

- **Cyfrowa tożsamość** – kryptograficznie weryfikowane przechowywanie i okazywanie oficjalnych dokumentów obywatela.
- **Bezpieczna komunikacja (E2EE)** – szyfrowana od końca do końca wymiana wiadomości między obywatelami oraz na linii obywatel–urząd.
- **Płynne zarządzanie i deklaracje** – głosowanie nad konkretnymi ustawami, delegowanie głosu oraz roczne moduły deklaracji budżetowych _(w trakcie przebudowy)_.
- **Rejestr usług i rozliczeń QR** – jeden panel do zarządzania żetonami pre-paid, subskrypcjami usług oraz weryfikowalnym rozliczaniem odbiorów _(planowane)_.
- **Wieloplatformowość** – natywne działanie na systemach Android, iOS oraz Windows.
- **Bezpieczeństwo Zero-Trust** – uwierzytelnianie biometryczne, limitowanie prób PIN, szyfrowanie kopertowe oraz automatyczna rotacja poświadczeń.

## Stos technologiczny i ekosystem

- **Aplikacja kliencka:** Flutter + Riverpod
- **Mikroserwisy backendowe:** Go — _Repozytorium:_ [services_obywatel_app](https://github.com/ZeroDayZ7/services_obywatel_app)
- **Panel rejestracji urzędowej:** Angular — _Repozytorium:_ [enrollment-app](https://github.com/ZeroDayZ7/enrollment-app)
- **Kryptografia i infrastruktura sekretów:** Rust (`kms-platform` / `vhsm-daemon`)
- **Warstwa danych:** PostgreSQL, Redis, MySQL
- **Uwierzytelnianie i tożsamość:** JWT, tożsamość obciążeń SPIFFE/SPIRE mTLS oraz protokoły E2EE oparte na Signal Protocol

## Bezpieczeństwo i rola KMS Platform

Bezpieczeństwo infrastruktury backendowej zapewnia dedykowana **KMS Platform**, odpowiadająca za zarządzanie sekretami w architekturze Zero-Trust we wszystkich mikroserwisach:

- **Szyfrowanie kopertowe (Envelope Encryption):** Scentralizowana hierarchia kluczy DEK (Data Encryption Key) i KEK (Key Encryption Key) izolująca wrażliwe dane osobowe (PII) oraz dokumenty obywateli.
- **Wstrzykiwanie sekretów przez Sidecar:** Lokalny agent sidecar oparty na gniazdach Unix Domain Socket (`secret-agent`), dostarczający krótkotrwałe sekrety bezpośrednio do mikroserwisów bez zapisywania ich na dysku.
- **Dynamiczna rotacja poświadczeń:** Automatyczna, bezprzerwowa rotacja danych dostępowych do baz danych **PostgreSQL** oraz tokenów ACL w **Redisie** dla poszczególnych mikroserwisów.
- **Ochrona po stronie klienta:** Szyfrowana lokalna pamięć, ochrona PIN z ograniczaniem liczby prób, logowanie biometryczne _(w trakcie wdrażania)_ oraz natychmiastowe wylogowanie na skompromitowanych urządzeniach.

## Architektura i mapa kodu

Szczegółowy opis punktu startowego aplikacji, sekwencji inicjalizacji, obserwatorów cyklu życia oraz drzewa komponentów znajdziesz w dokumentacji architektury:

- **[Przegląd architektury i uruchamiania](docs/INDEX.md)** — przepływ startowy krok po kroku, inicjalizacja usług i warstwy bezpieczeństwa.

<p align="center">
  <img src="docs/media/github-banner.png" alt="Obywatel Plus Banner" width="100%">
</p>

## Licencja

Licencja MIT – szczegóły w pliku [LICENSE](LICENSE).
