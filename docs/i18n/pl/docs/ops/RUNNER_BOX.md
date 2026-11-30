# Self-Hosted Runner Box Operations (.113 pool) (Polski)

🌐 **Languages:** 🇺🇸 [English](../../../../ops/RUNNER_BOX.md) · 🇪🇹 [am](../../../am/docs/ops/RUNNER_BOX.md) · 🇸🇦 [ar](../../../ar/docs/ops/RUNNER_BOX.md) · 🇦🇿 [az](../../../az/docs/ops/RUNNER_BOX.md) · 🇧🇬 [bg](../../../bg/docs/ops/RUNNER_BOX.md) · 🇧🇩 [bn](../../../bn/docs/ops/RUNNER_BOX.md) · 🇧🇦 [bs](../../../bs/docs/ops/RUNNER_BOX.md) · 🇨🇿 [cs](../../../cs/docs/ops/RUNNER_BOX.md) · 🇩🇰 [da](../../../da/docs/ops/RUNNER_BOX.md) · 🇩🇪 [de](../../../de/docs/ops/RUNNER_BOX.md) · 🇬🇷 [el](../../../el/docs/ops/RUNNER_BOX.md) · 🇪🇸 [es](../../../es/docs/ops/RUNNER_BOX.md) · 🇪🇪 [et](../../../et/docs/ops/RUNNER_BOX.md) · 🇮🇷 [fa](../../../fa/docs/ops/RUNNER_BOX.md) · 🇫🇮 [fi](../../../fi/docs/ops/RUNNER_BOX.md) · 🇫🇷 [fr](../../../fr/docs/ops/RUNNER_BOX.md) · 🇮🇪 [ga](../../../ga/docs/ops/RUNNER_BOX.md) · 🇮🇳 [gu](../../../gu/docs/ops/RUNNER_BOX.md) · 🇳🇬 [ha](../../../ha/docs/ops/RUNNER_BOX.md) · 🇮🇱 [he](../../../he/docs/ops/RUNNER_BOX.md) · 🇮🇳 [hi](../../../hi/docs/ops/RUNNER_BOX.md) · 🇭🇷 [hr](../../../hr/docs/ops/RUNNER_BOX.md) · 🇭🇺 [hu](../../../hu/docs/ops/RUNNER_BOX.md) · 🇦🇲 [hy](../../../hy/docs/ops/RUNNER_BOX.md) · 🇮🇩 [id](../../../id/docs/ops/RUNNER_BOX.md) · 🇳🇬 [ig](../../../ig/docs/ops/RUNNER_BOX.md) · 🇮🇹 [it](../../../it/docs/ops/RUNNER_BOX.md) · 🇯🇵 [ja](../../../ja/docs/ops/RUNNER_BOX.md) · 🇬🇪 [ka](../../../ka/docs/ops/RUNNER_BOX.md) · 🇰🇭 [km](../../../km/docs/ops/RUNNER_BOX.md) · 🇮🇳 [kn](../../../kn/docs/ops/RUNNER_BOX.md) · 🇰🇷 [ko](../../../ko/docs/ops/RUNNER_BOX.md) · 🇱🇹 [lt](../../../lt/docs/ops/RUNNER_BOX.md) · 🇱🇻 [lv](../../../lv/docs/ops/RUNNER_BOX.md) · 🇮🇳 [ml](../../../ml/docs/ops/RUNNER_BOX.md) · 🇮🇳 [mr](../../../mr/docs/ops/RUNNER_BOX.md) · 🇲🇾 [ms](../../../ms/docs/ops/RUNNER_BOX.md) · 🇲🇹 [mt](../../../mt/docs/ops/RUNNER_BOX.md) · 🇲🇲 [my](../../../my/docs/ops/RUNNER_BOX.md) · 🇳🇵 [ne](../../../ne/docs/ops/RUNNER_BOX.md) · 🇳🇱 [nl](../../../nl/docs/ops/RUNNER_BOX.md) · 🇳🇴 [no](../../../no/docs/ops/RUNNER_BOX.md) · 🇮🇳 [or](../../../or/docs/ops/RUNNER_BOX.md) · 🇮🇳 [pa](../../../pa/docs/ops/RUNNER_BOX.md) · 🇵🇭 [phi](../../../phi/docs/ops/RUNNER_BOX.md) · 🇵🇹 [pt](../../../pt/docs/ops/RUNNER_BOX.md) · 🇧🇷 [pt-BR](../../../pt-BR/docs/ops/RUNNER_BOX.md) · 🇷🇴 [ro](../../../ro/docs/ops/RUNNER_BOX.md) · 🇷🇺 [ru](../../../ru/docs/ops/RUNNER_BOX.md) · 🇱🇰 [si](../../../si/docs/ops/RUNNER_BOX.md) · 🇸🇰 [sk](../../../sk/docs/ops/RUNNER_BOX.md) · 🇸🇮 [sl](../../../sl/docs/ops/RUNNER_BOX.md) · 🇷🇸 [sr](../../../sr/docs/ops/RUNNER_BOX.md) · 🇸🇪 [sv](../../../sv/docs/ops/RUNNER_BOX.md) · 🇰🇪 [sw](../../../sw/docs/ops/RUNNER_BOX.md) · 🇮🇳 [ta](../../../ta/docs/ops/RUNNER_BOX.md) · 🇮🇳 [te](../../../te/docs/ops/RUNNER_BOX.md) · 🇹🇭 [th](../../../th/docs/ops/RUNNER_BOX.md) · 🇹🇷 [tr](../../../tr/docs/ops/RUNNER_BOX.md) · 🇺🇦 [uk-UA](../../../uk-UA/docs/ops/RUNNER_BOX.md) · 🇵🇰 [ur](../../../ur/docs/ops/RUNNER_BOX.md) · 🇺🇿 [uz](../../../uz/docs/ops/RUNNER_BOX.md) · 🇻🇳 [vi](../../../vi/docs/ops/RUNNER_BOX.md) · 🇳🇬 [yo](../../../yo/docs/ops/RUNNER_BOX.md) · 🇨🇳 [zh-CN](../../../zh-CN/docs/ops/RUNNER_BOX.md) · 🇹🇼 [zh-TW](../../../zh-TW/docs/ops/RUNNER_BOX.md)

---

Pula self-hostowana działa na maszynie **.113** (`tomni-proxmox-113`). Od 2026-10-18 każdy
runner OmniRoute ma **jedną rolę**, jedną etykietę oraz budżet pamięci/CPU dostosowany do zmierzonego
obciążenia. Slot Turbopack otrzymuje zasoby wymagane przez kompilację, a pozostałe sloty są dostosowane
do zmierzonych wartości szczytowych. Nadmiarowe przydzielenie zasobów na maszynie występuje tylko wtedy,
gdy kompilacja Turbopack zbiega się z kompilacją webpack Release-Green oraz zadaniem lintowania; swap
hosta (16 GB) przejmuje wtedy nadmiar, a ponieważ kompilacje dla pull requestów działają na runnerach
hostowanych, slot Turbopack przez większość czasu pozostaje bezczynny:

| runner               | etykieta          | rola                                                                                                                                                     | `MemoryHigh` / `MemoryMax` | `CPUQuota`  |
| -------------------- | ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------- | ----------- |
| `omniroute-113-5`    | `omni-build`      | kompilacje Turbopack: `ci.yml` `Build` (tylko push/dispatch), Docker amd64, `npm-publish`, `nightly-v4-build`, `preview-artifact`, nocna kompilacja a11y | 56 GB / 60 GB (swap 0)     | 1600 %      |
| `omniroute-113-6`    | `omni-release`    | Release-Green (`release-green` + `main-green`), kompilacja webpack                                                                                       | 20 GB / 24 GB (swap 4 GB)  | 800 %       |
| `omniroute-113-2`    | `omni-light`      | zadania nocne (Schemathesis, promptfoo, garak, k6) oraz `quality.yml` `lint-guard`                                                                       | 12 GB / 16 GB (swap 4 GB)  | 600 %       |
| `omniroute-113`      | `omni-light`      | ta sama pula co powyżej                                                                                                                                  | 8 GB / 12 GB               | 400 %       |
| OmniHeuris, OmniMind | (ich repozytoria) | tylko Dependabot (wartość szczytowa 155 MB dla każdego, 2026-10-18)                                                                                      | 4 GB / 6 GB                | 200 % każdy |

Pomiary z 2026-10-18:

| zasób     | wartość                                       | znaczenie dla planowania                                                                                                                                                                                                                                                                                                                                                                                       |
| --------- | --------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| RAM / CPU | **78 GB / 32 rdzenie**                        | produkcyjna kompilacja Turbopack osiągnęła bez limitu wartość szczytową 49 GB (`tests/unit/ci-build-bundler-webpack.test.ts`); w Next 16.3.8 sama faza kompilacji zajmuje ~40 GB (36 GB RSS w `next-build` oraz 17 procesów loadera po 3 GB, pomiar z 2026-10-18); kompilacja webpack zajmuje ~14–16 GB. Jedna kompilacja Turbopack i jedna webpack mogą działać jednocześnie; dwie kompilacje Turbopack — nie |
| swap      | 16 GB                                         | `omniroute-113-5` działa z wyłączonym swapem (`MemorySwapMax=0`), dzięki czemu niekontrolowana kompilacja jest zatrzymywana po osiągnięciu limitu zamiast powodować użycie swapu przez maszynę                                                                                                                                                                                                                 |
| `/tmp`    | **12 GB tmpfs = RAM**                         | wszystko, co jest tam przechowywane, zajmuje pamięć; pozostałości są usuwane po 3 h                                                                                                                                                                                                                                                                                                                            |
| CPU       | zaobserwowano obciążenie 60 przy 32 rdzeniach | przed wprowadzeniem limitów jedna kompilacja Turbopack (~1166 % CPU) wraz z zestawem testów pokrycia uruchomionym na tej samej maszynie blokowały sygnały heartbeat pozostałych listenerów (`The self-hosted runner lost communication`, #16853)                                                                                                                                                               |
| runnery   | **7 listenerów** (2026-10-28)                 | 5 OmniRoute + OmniHeuris + OmniMind; `omniroute-113-7` obsługuje także `omni-build`; `omniroute-113-3/-4/-8` usunięto z repozytorium (2026-10-28)                                                                                                                                                                                                                                                              |

Limity znajdują się w pliku `/etc/systemd/system/actions.runner.<…>.service.d/override.conf`
każdej jednostki (poprzednie wartości zachowano jako `override.conf.bak-20261018`) i zostały zastosowane
na działającym systemie za pomocą
`systemctl set-property --runtime … MemoryHigh=… MemoryMax=… CPUQuota=…` — bez restartu, więc żadne
uruchomione zadanie nie zostało przerwane. Etykiety są zmieniane za pośrednictwem API runnerów (`gh api -X DELETE repos/<repo>/actions/runners/<id>/labels/<label>` /
`gh api -X POST repos/<repo>/actions/runners/<id>/labels -f 'labels[]=<label>'`), również na działającym systemie.

## Instalacja skryptu czyszczącego (jednorazowo, na serwerze)

```bash
scp scripts/ops/runner-janitor.sh root@192.168.0.113:/opt/omniroute-ops/runner-janitor.sh
ssh root@192.168.0.113 'chmod +x /opt/omniroute-ops/runner-janitor.sh; apt-get install -y lsof'
# cron (root): co 30 min, zapisuj log do /var/log/runner-janitor.log
*/30 * * * * MAX_ACTIVE_RUNNERS=8 /opt/omniroute-ops/runner-janitor.sh >> /var/log/runner-janitor.log 2>&1
```

`lsof` jest wymagany: przed usunięciem skrypt czyszczący potwierdza, że ścieżka jest
bezczynna, wykonując pojedynczy zrzut otwartych plików. Bez tego narzędzia niczego
nie usuwa i informuje o tym (kod wyjścia 1). Każdą zmianę należy najpierw wypróbować
z opcją `--dry-run` — skrypt wypisze dokładnie, co by zrobił, nie wprowadzając żadnych zmian.

Co robi przy każdym uruchomieniu: usuwa nasze pozostałości (`runner-*`, `omniroute-*`,
`next-build*`, `e2e-build.tar.gz`) po **3 godz. na tmpfs** i po 24 godz. na dysku
w `_work/_temp`; kończy proces `next-build` starszy niż 75 min (żadne zadanie nie działa
tak długo — 2026-08-27 jedno działało przez 70 min po tym, jak GitHub uznał jego zadanie
za utracone); usuwa starsze niż 48 godz. katalogi robocze runnerów, których jednostka jest
**zatrzymana**; alarmuje przy wykorzystaniu dysku ≥ 85%, wartości pamięci PSI
`full/avg60` ≥ 10% oraz liczbie procesów nasłuchujących większej niż `MAX_ACTIVE_RUNNERS`
(z podziałem na omniroute/inne). Kod wyjścia 1 = wymagana interwencja; przeczytaj log.

Reguła 75 minut nie wykrywa kompilacji, której zadanie GitHub już porzucił. Gdy
`Runner.Listener` nie może odnowić zadania, w `_diag/Runner_*.log` pojawia się
`POST request to …/renewjob timed out after 100 seconds`, API zgłasza zadanie jako `completed`
(niepowodzenie) około dziesięciu minut po ostatnim udanym odnowieniu, a `next-build` nadal działa
bez przypisanego zadania (2026-10-18: kompilacja #17066 została oznaczona jako nieudana o 19:43,
a jej proces kompilacji pięć minut później nadal zajmował 40 GB). Potwierdź ref w najnowszym
`_diag/Worker_*.log`, a następnie wyślij SIGTERM wyłącznie do drzewa procesów kompilacji według
PID — `next-build`, `npm run build`, `build-next-isolated.mjs` oraz procesów roboczych `_work`.
Nigdy nie ingeruj w `Runner.Listener`, `RunnerService.js` ani `Runner.Worker`: proces roboczy
zgłosi zadanie jako anulowane, a listener sam wróci do trybu online.

## Jednostki runnerów: KillMode

Domyślne ustawienie runnera `KillMode=process` pozostawia procesy
`Runner.Worker → npm → next-build` uruchomione po zatrzymaniu lub ponownym uruchomieniu
jednostki — osierocona kompilacja nadal zużywa pamięć RAM i CPU bez przypisanego zadania.
Każda jednostka OmniRoute ma konfigurację uzupełniającą
(`/etc/systemd/system/actions.runner.diegosouzapw-OmniRoute.<name>.service.d/10-killmode.conf`)
z ustawieniem `KillMode=mixed`: najpierw SIGTERM do listenera, a po upływie
`TimeoutStop` SIGKILL do całej grupy cgroup. Ustawienie zacznie obowiązywać przy następnym
ponownym uruchomieniu jednostki — uruchamiaj ponownie **po jednym runnerze naraz,
wyłącznie gdy jest bezczynny**, wykonując sprawdzenie bezczynności i ponowne uruchomienie
w tym samym poleceniu.

## Zasady działania

- **Jedna kompilacja Turbopack na raz — wymuszana przez etykietę.** Każde zadanie, które uruchamia pełne Turbopack `next build`, celuje `[self-hosted, omni-build]` i tylko**`omniroute-113-5`** nosi tę etykietę: `ci.yml` `Build`, `npm-publish.yml` `publish`, `nightly-v4-build`, `preview-artifact`, nocna kompilacja a11y (#16853) i `docker-publish.yml`** amd64** (pakiet internetowy wewnątrz BuildKit — Turbopack tam spanikował, uruchom 33253576569). Noga arm64 Docker pozostaje na `ubuntu-24.04-arm`. `docker-publish` amd64 dzieli grupę współbieżności `heavy-build-main` z `ci.yml` `Build` (`cancel-in-progress: false`). Docker Silnik musi być włączony `omniroute-113-5`. Drugie gniazdo Turbopack nie mieści 78 GB (2 × 33–37 GB plus reszta pudełka); drugie miejsce jest bezpieczne tylko w przypadku kompilacji pakietów internetowych.
- **Kompilacje z żądaniem ściągnięcia są uruchamiane na serwerze (18.10.2026).** `ci.yml` `Build` osiąga `omni-build` tylko dla `push` i `workflow_dispatch`; każdy `pull_request` (własnego pochodzenia lub fork) i `merge_group` Build działają na `ubuntu-latest` z pakietem internetowym. Przy każdym PR własnego pochodzenia kierowanym do gniazda, kompilacja Turbopack utrzymywała go przez 29–58 minut, 18 kompilacji czekało w kolejce do 18 godzin, a kompilacja push z linii wydawniczej otrzymywała to miejsce raz na 40 zadań. Hostowana ta sama kompilacja PR zajmuje 8–12 minut obok innych zadań PR. Turbopack, pakiet pakietowy `npm-publish`, pozostaje używany na linii wydania przez conocną kompilację a11y domyślnej gałęzi (04:41 UTC), przez każdą kompilację push lub wysyłającą, która dociera do slotu, oraz przez samo `npm-publish`. `tests/unit/build/heavy-build-queue.test.ts` przypina bramę składającą się z czterech klauzul.
- **Nigdy nie dopasowuj rozmiaru gniazda Turbopack poniżej jego zmierzonych potrzeb.** W dniu 18.10.2026 o godzinie 18:06 slot został obniżony z 56G/60G do 40G/44G, aby zrobić miejsce dla `omni-release`. Faza kompilacji zajmowała `MemoryHigh` przez cały czas (pamięć PSI `full` 30–43%), a `Runner.Listener`, który współdzieli cgroup, nie mógł odnowić swojego zadania. 56G/60G właściciela z 2026-10-17 zostało przywrócone tego samego dnia. Poniżej tej wartości kompilacja nie powiedzie się; bije i praca zostaje utracona.
- **Release-Green ma swoje własne miejsce (2026-10-18).** Do tego czasu obie walidacje Release-Green odbywały się na `omni-build`: przy każdym naciśnięciu (~10/hour, 97 ze 100 przebiegów wypychania zostało anulowanych w połowie pracy w ciągu jednego dnia) i trzy pełne cykle ~ po 2 godziny dziennie (przemiatanie o 05:29 czekało 6 godzin na slot) — pojedynczy slot kompilacji był kilkakrotnie przekroczony, a kompilacje PR własnego pochodzenia czekały godzinami. `release-green` i `main-green` teraz celują `omni-release` (tylko `omniroute-113-6` ) za pomocą `OMNIROUTE_USE_TURBOPACK=0`, a rozpoczęty bieg nie jest już anulowany przez nowsze push (oczekujący slot nadal zwija burzę). `tests/unit/build/runner-capacity-routing.test.ts` przypina routing, przełącznik pakietu internetowego i nic na `omni-release` nie buduje się za pomocą Turbopack.
- **Lekki basen: `omni-light`.** `omniroute-113` i `omniroute-113-2` prowadzą nocne serwisy, które wymagają `next build` działającego wyłącznie na zapleczu (~ 5–6 GB; pakiet internetowy) i `quality.yml` `lint-guard`. `omniroute-113` miał `MemoryHigh=4G` do 18.10.2026 r. — kompilacja Promptfoo przetrwała tam 54 minuty; 8 GB usuwa dławienie.
- **Celowo mniejsza liczba słuchaczy.** Cztery jednostki OmniRoute zostały wyłączone 29.08.2026 r. — każdy dodatkowy słuchacz to kolejny dzierżawca powyższego budżetu pamięci. Sufit woźnego wynosi 8 (`MAX_ACTIVE_RUNNERS=8` w cron): liczy każde `Runner.Listener` na pudełku, a OmniHeuris + OmniMind dodaje dwa do naszych pięciu.
- **Zadania Unit i Vitest pozostają hostowane.** `ci.yml` wysyła swoje fragmenty jednostek i zadanie Vitest do `[self-hosted, omni-ci]` tylko wtedy, gdy zmienna repozytorium `vars.USE_VPS_TEST_RUNNER` to `true`, i wtedy tylko w przypadku uruchomienia `pull_request` w tym samym repozytorium; widelce, `merge_group` i pchnięcia pozostają na `ubuntu-latest` (`tests/unit/vps-runner-variable-scope.test.ts`). Zmienna to `false`. W dniu 28.10.2026 r. trzem 4-rdzeniowym słuchaczom `omni-ci` zajęło to 250–270 s dla `npm ci`, a każdy fragment jednostkowy osiągnął limit 30-minutowego zadania, w porównaniu z 634 s dla ~ w przypadku hostowanego fragmentu, przy obciążeniu 17–24. Słuchacze zostali usunięci. Nie włączaj ponownie zmiennej bez odbiorników dostosowanych do fragmentu jednostki.
- **Zasięg jednostek wymaga każdego fragmentu na jednej ścieżce realizacji transakcji.** Każdy fragment jednostki łączy swoje własne pokrycie V8 w części, a zadanie `Coverage` składa 16 części (`docs/architecture/QUALITY_GATES.md`, „Zasięg jednostki: połączone na fragment”). Część częściowa nie zawiera dowodów transformacji, więc `prepare-v8-coverage.mjs combine` odrzuca części scalone w ramach różnych korzeni kasowania (`partial-checkout-roots-differ`). Gdy zmienna jest włączona, fragmenty żądania ściągnięcia z tego samego repozytorium działają na samodzielnie hostowanych gniazdach pod własnymi ścieżkami `_work`, a sprawdzenie przez `Coverage` każdego takiego żądania ściągnięcia kończy się niepowodzeniem w przypadku tej odmowy. Przed włączeniem zmiennej albo zmień `ci.yml`, tak aby fragmenty jednostek pozostały hostowane (zmienna przenosi również zadanie Vitest ), albo spraw, aby części składowe przenosiły dowód transformacji, `combine` potrzebuje do rzutowania jednego układu na drugi.
- **Nigdy nie czyść `/tmp` ani `_work` ręcznie, gdy którykolwiek biegacz jest zajęty.** Opcja „Zaznacz, a następnie usuń” z przerwą między nimi pokazuje, w jaki sposób zadanie tworzenia na żywo utraciło `_work` w dniu 27.08.2026 r. Woźny przeprowadza kontrolę i przeprowadzkę w jednym kroku; niech to.
- Zatrzymanie biegacza w połowie zadania anuluje zadanie (obserwowane na żywo): `systemctl stop` tylko wtedy, gdy jego słuchacz nie ma dziecka `Runner.Worker` — i wykonaj to jednym poleceniem.
- Przepływy pracy nie mogą parkować artefaktów w `/tmp` (jest to RAM). Pobranie do `$RUNNER_TEMP` (na dysk, na moduł) — artefakt 1.3 GB `next-build` wylądował na tmpfs po 27–32 minutach, a przesłanie z dysku 2 minuty.
- `.15` VPS jest — wyłącznie homologacyjnym i nigdy nie obsługuje prowadnic CI.

## Tor hostowany (biegacze hostowani na GitHubie)

Repozytorium należy do organizacji `cheaper-inference`, na stronie** Zespół** plan:** 60 równoczesnych zadań hostowanych** , współdzielone przez każde repozytorium w organizacji, każde sprawdzenie PR, każdy przepływ pracy wyzwalany przez wypychanie i domyślną konfigurację CodeQL. Poniższe wartości zostały zmierzone na** Zawodowiec** plan (40 równoczesnych zadań hostowanych). Zmierzone 18.10.2026 r. podczas kampanii łączenia (~ 10 merges/hour na `release/v3.8.52`):** 2500 przebiegów przepływu pracy utworzonych w ciągu 24 godzin** , 44 pchnięcia do gałęzi w ciągu 6 godzin,** 106 hostowanych zadań w kolejce** podczas gdy czeki PR czekały godzinami, a PRs zostały połączone bez nich. Dziewięć przepływów pracy uruchamianych przy każdym wypchnięciu do oddziału:

| za naciśnięcie do `release/v*`              | hostowane oferty pracy | wynik pod burzą                                                      | od 2026-10-18                                                                       |
| ------------------------------------------- | ---------------------: | -------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `ci.yml` (pełna matryca)                    |                  do 30 | anulowane następnym naciśnięciem, 24 z 24 w ciągu dnia               | nie został uruchomiony po naciśnięciu `release/**` (PR run + Release-Green)         |
| `quality.yml`                               |                     ~6 | odwołany, 23 z 23                                                    | nie rozpoczęło się po naciśnięciu `release/**`                                      |
| `Release-Green` `--quick`                   |                      0 | działał na `omni-build`, anulowano 97 ze 100                         | slot `omni-release`, nigdy nie anulowany, oczekujący przebieg załamuje się          |
| `Lock released branch`, `OpenSSF Scorecard` |                      2 | jedno uruchomienie w kolejce na naciśnięcie                          | jeden bieg na refa (`tests/unit/build/hosted-lane-concurrency.test.ts`)             |
| `Release acceptance` (raport w tle)         |                      1 | jedno hostowane `npm ci` na każde naciśnięcie, nigdy nie anulowane   | niezmieniony kandydat — na filtr `paths:`                                           |
| `Publish to Docker Hub` → `Deploy to VPS`   |                      2 | anulowane za naciśnięciem; amd64 leg konkuruje na `omni-build`       | niezmieniony kanał wdrażania właściciela —                                          |
| domyślna konfiguracja CodeQL (`dynamic`)    |                      4 | `javascript-typescript`, `actions`, `c-cpp`, `python` na naciśnięcie | niezmienione — Ustawienia → Kod bezpieczeństwa; `c-cpp`/`python` nic tu nie skanuje |

`tests/unit/build/push-storm-diet.test.ts` przypina spust `main` -only `ci.yml` i `quality.yml`. Efekt uboczny: Codecov nie otrzymuje już podstawowego przesyłania za każdym razem, gdy wypychane jest wydanie (krok ma charakter informacyjny i `continue-on-error`); bramka pokrycia w repo i komentarz PR pozostają niezmienione.

**Większa pojemność hostowana samodzielnie nie naprawia kolejki hostowanej.** Devbox (`devbox-vm-06-dev002`, 24 vCPU / 54 GB) mógłby hostować biegacza, ale sesje agenta już utrzymują obciążenie na poziomie 20–26, kontener agenta nie ma demona Docker, a hostowana jest nasycona linia. Skrzynka `.113` miała 71 GB wolnych i ładowała 5–8 w tym samym momencie; jego ograniczeniem jest powyższy budżet pamięci na słuchacza (maksymalnie 6 słuchaczy), a nie CPU. Pozostałe dźwignie to dźwignie procesowe: przeprowadź kampanię PRs przez kolejkę Mergify (`label=queue`, partie dzielą jedno uruchomienie `merge_group` CI zamiast jednego uruchomienia na PR plus jedno na push), przytnij domyślne języki konfiguracji CodeQL i filtruj `release-acceptance.yml` według plików, które czyta.

> **19.11.2026: kolejka scalania Mergify została wycofana** (decyzja właściciela). `.mergify.yml` nie definiuje już kolejki i odrzuca polecenia Mergify, które łączą lub przepisują żądanie ściągnięcia. Wydania PRs są łączone ręcznie w ramach zestawu reguł repozytorium „Wymagaj zielonych bramek w aktywnym wydaniu” (`Gate / CI` + `Gate / Quality`) do momentu uruchomienia omni-queue w trybie na żywo, a następnie poprzez omni-queue ( [OMNI_QUEUE.md](./OMNI_QUEUE.md) ). Powyższa dźwignia Scal już nie istnieje.
