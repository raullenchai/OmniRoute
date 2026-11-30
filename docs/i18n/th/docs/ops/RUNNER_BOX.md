# Self-Hosted Runner Box Operations (.113 pool) (ไทย)

🌐 **Languages:** 🇺🇸 [English](../../../../ops/RUNNER_BOX.md) · 🇪🇹 [am](../../../am/docs/ops/RUNNER_BOX.md) · 🇸🇦 [ar](../../../ar/docs/ops/RUNNER_BOX.md) · 🇦🇿 [az](../../../az/docs/ops/RUNNER_BOX.md) · 🇧🇬 [bg](../../../bg/docs/ops/RUNNER_BOX.md) · 🇧🇩 [bn](../../../bn/docs/ops/RUNNER_BOX.md) · 🇧🇦 [bs](../../../bs/docs/ops/RUNNER_BOX.md) · 🇨🇿 [cs](../../../cs/docs/ops/RUNNER_BOX.md) · 🇩🇰 [da](../../../da/docs/ops/RUNNER_BOX.md) · 🇩🇪 [de](../../../de/docs/ops/RUNNER_BOX.md) · 🇬🇷 [el](../../../el/docs/ops/RUNNER_BOX.md) · 🇪🇸 [es](../../../es/docs/ops/RUNNER_BOX.md) · 🇪🇪 [et](../../../et/docs/ops/RUNNER_BOX.md) · 🇮🇷 [fa](../../../fa/docs/ops/RUNNER_BOX.md) · 🇫🇮 [fi](../../../fi/docs/ops/RUNNER_BOX.md) · 🇫🇷 [fr](../../../fr/docs/ops/RUNNER_BOX.md) · 🇮🇪 [ga](../../../ga/docs/ops/RUNNER_BOX.md) · 🇮🇳 [gu](../../../gu/docs/ops/RUNNER_BOX.md) · 🇳🇬 [ha](../../../ha/docs/ops/RUNNER_BOX.md) · 🇮🇱 [he](../../../he/docs/ops/RUNNER_BOX.md) · 🇮🇳 [hi](../../../hi/docs/ops/RUNNER_BOX.md) · 🇭🇷 [hr](../../../hr/docs/ops/RUNNER_BOX.md) · 🇭🇺 [hu](../../../hu/docs/ops/RUNNER_BOX.md) · 🇦🇲 [hy](../../../hy/docs/ops/RUNNER_BOX.md) · 🇮🇩 [id](../../../id/docs/ops/RUNNER_BOX.md) · 🇳🇬 [ig](../../../ig/docs/ops/RUNNER_BOX.md) · 🇮🇹 [it](../../../it/docs/ops/RUNNER_BOX.md) · 🇯🇵 [ja](../../../ja/docs/ops/RUNNER_BOX.md) · 🇬🇪 [ka](../../../ka/docs/ops/RUNNER_BOX.md) · 🇰🇭 [km](../../../km/docs/ops/RUNNER_BOX.md) · 🇮🇳 [kn](../../../kn/docs/ops/RUNNER_BOX.md) · 🇰🇷 [ko](../../../ko/docs/ops/RUNNER_BOX.md) · 🇱🇹 [lt](../../../lt/docs/ops/RUNNER_BOX.md) · 🇱🇻 [lv](../../../lv/docs/ops/RUNNER_BOX.md) · 🇮🇳 [ml](../../../ml/docs/ops/RUNNER_BOX.md) · 🇮🇳 [mr](../../../mr/docs/ops/RUNNER_BOX.md) · 🇲🇾 [ms](../../../ms/docs/ops/RUNNER_BOX.md) · 🇲🇹 [mt](../../../mt/docs/ops/RUNNER_BOX.md) · 🇲🇲 [my](../../../my/docs/ops/RUNNER_BOX.md) · 🇳🇵 [ne](../../../ne/docs/ops/RUNNER_BOX.md) · 🇳🇱 [nl](../../../nl/docs/ops/RUNNER_BOX.md) · 🇳🇴 [no](../../../no/docs/ops/RUNNER_BOX.md) · 🇮🇳 [or](../../../or/docs/ops/RUNNER_BOX.md) · 🇮🇳 [pa](../../../pa/docs/ops/RUNNER_BOX.md) · 🇵🇭 [phi](../../../phi/docs/ops/RUNNER_BOX.md) · 🇵🇱 [pl](../../../pl/docs/ops/RUNNER_BOX.md) · 🇵🇹 [pt](../../../pt/docs/ops/RUNNER_BOX.md) · 🇧🇷 [pt-BR](../../../pt-BR/docs/ops/RUNNER_BOX.md) · 🇷🇴 [ro](../../../ro/docs/ops/RUNNER_BOX.md) · 🇷🇺 [ru](../../../ru/docs/ops/RUNNER_BOX.md) · 🇱🇰 [si](../../../si/docs/ops/RUNNER_BOX.md) · 🇸🇰 [sk](../../../sk/docs/ops/RUNNER_BOX.md) · 🇸🇮 [sl](../../../sl/docs/ops/RUNNER_BOX.md) · 🇷🇸 [sr](../../../sr/docs/ops/RUNNER_BOX.md) · 🇸🇪 [sv](../../../sv/docs/ops/RUNNER_BOX.md) · 🇰🇪 [sw](../../../sw/docs/ops/RUNNER_BOX.md) · 🇮🇳 [ta](../../../ta/docs/ops/RUNNER_BOX.md) · 🇮🇳 [te](../../../te/docs/ops/RUNNER_BOX.md) · 🇹🇷 [tr](../../../tr/docs/ops/RUNNER_BOX.md) · 🇺🇦 [uk-UA](../../../uk-UA/docs/ops/RUNNER_BOX.md) · 🇵🇰 [ur](../../../ur/docs/ops/RUNNER_BOX.md) · 🇺🇿 [uz](../../../uz/docs/ops/RUNNER_BOX.md) · 🇻🇳 [vi](../../../vi/docs/ops/RUNNER_BOX.md) · 🇳🇬 [yo](../../../yo/docs/ops/RUNNER_BOX.md) · 🇨🇳 [zh-CN](../../../zh-CN/docs/ops/RUNNER_BOX.md) · 🇹🇼 [zh-TW](../../../zh-TW/docs/ops/RUNNER_BOX.md)

---

พูลแบบโฮสต์เองทำงานอยู่บนเครื่อง **.113** (`tomni-proxmox-113`) ตั้งแต่ 2026-10-18 รันเนอร์
OmniRoute แต่ละตัวมี **บทบาทเดียว** ป้ายกำกับเดียว และงบหน่วยความจำ/CPU ที่ปรับขนาดตามปริมาณงาน
ที่วัดได้ สล็อต Turbopack ได้รับทรัพยากรตามที่บิลด์ต้องใช้ ส่วนสล็อตอื่นได้รับการปรับขนาดตาม
ค่าสูงสุดที่วัดได้ เครื่องจะจัดสรรทรัพยากรเกินจริงเฉพาะเมื่อบิลด์ Turbopack เกิดขึ้นพร้อมกับบิลด์
webpack ของ Release-Green และงาน lint โดย swap ของโฮสต์ (16 GB) จะรองรับส่วนเกินนั้น และเนื่องจาก
Build ของ pull request ทำงานบนรันเนอร์แบบ hosted สล็อต Turbopack จึงว่างเกือบตลอดเวลา:

| รันเนอร์             | ป้ายกำกับ         | บทบาท                                                                                                                                             | `MemoryHigh` / `MemoryMax` | `CPUQuota`  |
| -------------------- | ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------- | ----------- |
| `omniroute-113-5`    | `omni-build`      | บิลด์ Turbopack: `ci.yml` `Build` (เฉพาะ push/dispatch), Docker amd64, `npm-publish`, `nightly-v4-build`, `preview-artifact` และบิลด์ a11y รายคืน | 56 GB / 60 GB (swap 0)     | 1600 %      |
| `omniroute-113-6`    | `omni-release`    | Release-Green (`release-green` + `main-green`), บิลด์ webpack                                                                                     | 20 GB / 24 GB (swap 4 GB)  | 800 %       |
| `omniroute-113-2`    | `omni-light`      | งานรายคืน (Schemathesis, promptfoo, garak, k6) และ `quality.yml` `lint-guard`                                                                     | 12 GB / 16 GB (swap 4 GB)  | 600 %       |
| `omniroute-113`      | `omni-light`      | พูลเดียวกับด้านบน                                                                                                                                 | 8 GB / 12 GB               | 400 %       |
| OmniHeuris, OmniMind | (รีโพของแต่ละตัว) | เฉพาะ Dependabot (สูงสุดตัวละ 155 MB, 2026-10-18)                                                                                                 | 4 GB / 6 GB                | ตัวละ 200 % |

วัดเมื่อ 2026-10-18:

| ทรัพยากร  | ค่า                             | ความหมายต่อการจัดตารางงาน                                                                                                                                                                                                                                                                                                                                                                                 |
| --------- | ------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| RAM / CPU | **78 GB / 32 คอร์**             | บิลด์ Turbopack สำหรับ production มีค่าสูงสุด 49 GB เมื่อไม่จำกัด (`tests/unit/ci-build-bundler-webpack.test.ts`); บน Next 16.3.8 เฉพาะขั้นตอน compile ใช้ค้างอยู่ที่ ~40 GB (RSS 36 GB ใน `next-build` รวมกับ loader worker 17 ตัวที่ตัวละ 3 GB วัดเมื่อ 2026-10-18); บิลด์ webpack อยู่ที่ ~14–16 GB บิลด์ Turbopack หนึ่งงานกับบิลด์ webpack หนึ่งงานทำงานร่วมกันได้ แต่บิลด์ Turbopack สองงานทำไม่ได้ |
| swap      | 16 GB                           | `omniroute-113-5` ทำงานโดยปิด swap (`MemorySwapMax=0`) ดังนั้นบิลด์ที่ใช้ทรัพยากรผิดปกติจะถูกหยุดที่ขีดจำกัดของมันแทนที่จะทำให้เครื่องใช้ swap                                                                                                                                                                                                                                                            |
| `/tmp`    | **tmpfs 12 GB = RAM**           | ทุกอย่างที่เก็บไว้ในนั้นใช้หน่วยความจำ โดยไฟล์ตกค้างจะถูกล้างหลังจาก 3 ชม.                                                                                                                                                                                                                                                                                                                                |
| CPU       | พบโหลด 60 บน 32 คอร์            | ก่อนกำหนดโควตา บิลด์ Turbopack หนึ่งงาน (~1166 % CPU) ร่วมกับชุดทดสอบ coverage บนเครื่องเดียวกันทำให้สัญญาณ heartbeat ของ listener ตัวอื่นขาดช่วง (`The self-hosted runner lost communication`, #16853)                                                                                                                                                                                                   |
| รันเนอร์  | **listener 7 ตัว** (2026-10-28) | OmniRoute 5 ตัว + OmniHeuris + OmniMind; `omniroute-113-7` รับ `omni-build` ด้วย; `omniroute-113-3/-4/-8` ถูกลบออกจาก repo แล้ว (2026-10-28)                                                                                                                                                                                                                                                              |

ขีดจำกัดอยู่ใน `/etc/systemd/system/actions.runner.<…>.service.d/override.conf` ของแต่ละ unit
(ค่าเดิมเก็บไว้เป็น `override.conf.bak-20261018`) และถูกนำไปใช้ขณะระบบทำงานด้วย
`systemctl set-property --runtime … MemoryHigh=… MemoryMax=… CPUQuota=…` — ไม่มีการรีสตาร์ต จึงไม่มี
งานที่กำลังทำงานได้รับผลกระทบ ป้ายกำกับเปลี่ยนผ่าน runners API (`gh api -X DELETE repos/<repo>/actions/runners/<id>/labels/<label>` /
`gh api -X POST repos/<repo>/actions/runners/<id>/labels -f 'labels[]=<label>'`) ขณะระบบทำงานเช่นกัน

## ติดตั้ง janitor (ครั้งเดียวบนเซิร์ฟเวอร์)

```bash
scp scripts/ops/runner-janitor.sh root@192.168.0.113:/opt/omniroute-ops/runner-janitor.sh
ssh root@192.168.0.113 'chmod +x /opt/omniroute-ops/runner-janitor.sh; apt-get install -y lsof'
# cron (root): ทุก 30 นาที บันทึกล็อกไปยัง /var/log/runner-janitor.log
*/30 * * * * MAX_ACTIVE_RUNNERS=8 /opt/omniroute-ops/runner-janitor.sh >> /var/log/runner-janitor.log 2>&1
```

จำเป็นต้องมี `lsof`: janitor จะยืนยันว่าพาธไม่มีการใช้งานด้วยสแนปช็อตรายการไฟล์ที่เปิดอยู่หนึ่งครั้งก่อนลบ และหากไม่มีเครื่องมือนี้ ระบบจะไม่ลบอะไรเลยพร้อมแจ้งให้ทราบ
(exit 1) ให้ลองการเปลี่ยนแปลงใดๆ ด้วย `--dry-run` ก่อน — ระบบจะแสดงสิ่งที่จะทำอย่างละเอียดและจะไม่แก้ไขสิ่งใด

สิ่งที่ทำในแต่ละครั้ง: กวาดล้างไฟล์ตกค้างของเราเอง (`runner-*`, `omniroute-*`,
`next-build*`, `e2e-build.tar.gz`) หลังจาก **3 ชม. บน tmpfs** และ 24 ชม. บนดิสก์
`_work/_temp`; หยุด `next-build` ที่มีอายุมากกว่า 75 นาที (ไม่มีงานใดทำงานนานขนาดนั้น — เมื่อ
2026-08-27 มีงานหนึ่งทำงานนาน 70 นาทีหลังจาก GitHub ประกาศว่างานสูญหายไปแล้ว); ลบ
checkout ที่เก่ากว่า 48 ชม. ของ runner ซึ่ง unit **หยุดทำงาน**; แจ้งเตือนเมื่อดิสก์ ≥ 85%, memory PSI
`full/avg60` ≥ 10% และมี listener มากกว่า `MAX_ACTIVE_RUNNERS` (พร้อมแจกแจงเป็น
omniroute/อื่นๆ) Exit 1 = ต้องตรวจสอบ; อ่านล็อก

กฎ 75 นาทีตรวจไม่พบบิลด์ที่ GitHub ยกเลิกการติดตามไปแล้ว เมื่อ
`Runner.Listener` ไม่สามารถต่ออายุงานได้ `_diag/Runner_*.log` จะแสดง
`POST request to …/renewjob timed out after 100 seconds`, API จะรายงานว่างาน `completed`
(ล้มเหลว) ประมาณสิบนาทีหลังจากการต่ออายุสำเร็จครั้งล่าสุด และ `next-build` จะยังคงทำงานต่อไป
โดยไม่มีงานผูกอยู่ (2026-10-18: Build ของ #17066 ล้มเหลวเมื่อ 19:43 และบิลด์ของงานดังกล่าวยังคง
ครองพื้นที่ 40 GB ในอีกห้านาทีต่อมา) ยืนยัน ref ใน `_diag/Worker_*.log` ไฟล์ล่าสุด จากนั้น
ส่ง SIGTERM เฉพาะไปยังแผนผังโปรเซสของบิลด์ตาม PID — `next-build`, `npm run build`, `build-next-isolated.mjs` และ
worker ใน `_work` ห้ามแตะต้อง `Runner.Listener`, `RunnerService.js` หรือ `Runner.Worker`:
worker จะรายงานว่างานถูกยกเลิก และ listener จะกลับมาออนไลน์เอง

## Unit ของ runner: KillMode

`KillMode=process` ค่าเริ่มต้นของ runner จะปล่อยให้ `Runner.Worker → npm → next-build`
ทำงานต่อไปเมื่อ unit ถูกหยุดหรือรีสตาร์ต — บิลด์กำพร้าจะยังคงใช้ RAM และ
CPU โดยไม่มีงานผูกอยู่ OmniRoute unit ทุกตัวมี drop-in
(`/etc/systemd/system/actions.runner.diegosouzapw-OmniRoute.<name>.service.d/10-killmode.conf`)
ที่กำหนด `KillMode=mixed`: ส่ง SIGTERM ไปยัง listener ก่อน แล้วจึงส่ง SIGKILL ไปยัง cgroup ทั้งหมดเมื่อถึง
`TimeoutStop` การตั้งค่านี้จะมีผลเมื่อรีสตาร์ต unit ครั้งถัดไป — รีสตาร์ต **ครั้งละหนึ่ง runner
และเฉพาะเมื่อไม่มีงานอยู่เท่านั้น** โดยให้การตรวจสอบว่าไม่มีงานและการรีสตาร์ตอยู่ในคำสั่งเดียวกัน

## กฎการดำเนินงาน

- **Turbopack บิลด์ครั้งละหนึ่ง — บังคับใช้โดยป้ายกำกับ** ทุกงานที่รันแบบเต็ม Turbopack `next build` เป้าหมาย `[self-hosted, omni-build]` และเท่านั้น**`omniroute-113-5`** มีป้ายกำกับนั้น: `ci.yml` `Build`, `npm-publish.yml` `publish`, `nightly-v4-build`, `preview-artifact`, a11y build ทุกคืน (#16853) และ `docker-publish.yml`** amd64** (webpack ภายใน BuildKit — Turbopack ตื่นตระหนกที่นั่น เรียกใช้ 33253576569) ขา arm64 Docker อยู่บน `ubuntu-24.04-arm` `docker-publish` amd64 แชร์กลุ่มการทำงานพร้อม `heavy-build-main` กับ `ci.yml` `Build` (`cancel-in-progress: false`) Docker Engine จะต้องเปิดอยู่ `omniroute-113-5` ช่อง Turbopack ที่สองไม่พอดีกับ 78 GB (2 × 33–37 GB บวกส่วนที่เหลือของกล่อง) ช่องที่สองปลอดภัยสำหรับการสร้าง webpack เท่านั้น
- **Pull-request Builds รันโฮสต์ (2026-10-18)** `ci.yml` `Build` ถึง `omni-build` สำหรับ `push` และ `workflow_dispatch` เท่านั้น ; ทุก `pull_request` (ต้นกำเนิดของตัวเองหรือทางแยก) และ `merge_group` Build ทำงานบน `ubuntu-latest` ด้วย webpack เมื่อ PR ต้นกำเนิดของตัวเองทุกตัวถูกส่งไปยังสล็อต Turbopack Build จะใช้เวลา 29–58 นาที, 18 Builds เข้าคิวนานถึง 18 ชั่วโมง และ Build Build ของ release line เองได้เข้าสล็อตหนึ่งครั้งใน 40 งาน เมื่อโฮสต์แล้ว PR Build เดียวกันจะใช้เวลา 8–12 นาที ถัดจากงานอื่นๆ ของ PRTurbopack ซึ่งเป็นเครื่องรวม `npm-publish` จัดส่ง ยังคงใช้งานบน release line โดยบิลด์ a11y ทุกคืนของสาขาเริ่มต้น (04:41 UTC) โดยการพุชหรือการส่งบิลทุกครั้งที่ไปถึงสล็อต และโดย `npm-publish` เอง `tests/unit/build/heavy-build-queue.test.ts` ปักหมุดเกตสี่ส่วน
- **อย่าปรับขนาดช่อง Turbopack ให้ต่ำกว่าความต้องการที่วัดได้** ในวันที่ 10-10-2569 เวลา 18:06 น. ช่องถูกลดระดับจาก 56G/60G เป็น 40G/44G เพื่อให้มีที่ว่างสำหรับ `omni-release` ขั้นตอนการคอมไพล์อยู่ที่ `MemoryHigh` ตลอดการรัน (หน่วยความจำ PSI `full` 30–43 %) และ `Runner.Listener` ซึ่งแชร์ cgroup ไม่สามารถต่ออายุงานได้ 56G/60G ของเจ้าของปี 2026-10-17 ได้รับการบูรณะในวันเดียวกัน ต่ำกว่าค่านั้นบิลด์จะไม่ล้มเหลว มันพังและงานก็หายไป
- **Release-Green มีช่องของตัวเอง (2026-10-18)** ก่อนหน้านั้นการตรวจสอบ Release-Green ทั้งสองทำงานบน `omni-build`: ในทุก ๆ push (~10/hour, 97 จาก 100 push run ถูกยกเลิกกลางงานในหนึ่งวัน) และ ~ 2 h เต็มกวาดสามครั้งต่อวัน (การกวาดเวลา 05:29 น. รอ 6 ชั่วโมงสำหรับสล็อต) — สล็อต build เดียวมีการสมัครรับข้อมูลมากเกินไปหลายครั้งและ PR Builds ต้นกำเนิดของตัวเองรอเป็นเวลาหลายชั่วโมง ตอนนี้ `release-green` และ `main-green` กำหนดเป้าหมาย `omni-release` (`omniroute-113-6` เท่านั้น) ด้วย `OMNIROUTE_USE_TURBOPACK=0` และการรันที่เริ่มต้นจะไม่ถูกยกเลิกโดยการพุชที่ใหม่กว่าอีกต่อไป (ช่องที่รอดำเนินการยังคงยุบพายุ) `tests/unit/build/runner-capacity-routing.test.ts` ปักหมุดการกำหนดเส้นทางสวิตช์ webpack และไม่มีอะไรบน `omni-release` ที่สร้างด้วย Turbopack
- **สระน้ำเบา: `omni-light`.** `omniroute-113` และ `omniroute-113-2` รัน nightlies ที่ต้องการ `next build` แบ็กเอนด์เท่านั้น (~ 5–6 GB; webpack) และ `quality.yml` `lint-guard` `omniroute-113` มี `MemoryHigh=4G` จนถึง 18-10-2569 — การสร้าง promptfoo เรียกคืนตลอด 54 นาทีที่นั่น 8 GB จะลบการควบคุมปริมาณ
- **ผู้ฟังโดยตั้งใจน้อยลง** หน่วย OmniRoute สี่หน่วยถูกปิดใช้งานในวันที่ 29-08-2569 — ผู้ฟังพิเศษแต่ละรายเป็นผู้เช่ารายอื่นสำหรับงบประมาณหน่วยความจำด้านบน เพดานภารโรงคือ 8 (`MAX_ACTIVE_RUNNERS=8` ใน cron): มันนับทุกๆ `Runner.Listener` บนกล่อง และ OmniHeuris + OmniMind บวกสองเข้ากับห้าของเรา
- **งานหน่วยและ Vitest ยังคงโฮสต์อยู่** `ci.yml` ส่งส่วนแบ่งหน่วยและงาน Vitest ไปที่ `[self-hosted, omni-ci]` เฉพาะเมื่อตัวแปรพื้นที่เก็บข้อมูล `vars.USE_VPS_TEST_RUNNER` เป็น `true` จากนั้นเฉพาะสำหรับการรัน `pull_request` ในพื้นที่เก็บข้อมูลเดียวกันเท่านั้น ส้อม, `merge_group` และพุชจะอยู่บน `ubuntu-latest` (`tests/unit/vps-runner-variable-scope.test.ts`) ตัวแปรคือ `false` ในวันที่ 28-10-2569 ผู้ฟัง `omni-ci` แบบ 4 คอร์สามคนใช้เวลา 250–270 วินาทีสำหรับ `npm ci` และทุกส่วนแบ่งหน่วยใช้งานถึงขีดจำกัดงาน 30 นาที เทียบกับ ~ 634 วินาทีสำหรับส่วนแบ่งที่โฮสต์ โดยมีกล่องที่โหลด 17–24 ผู้ฟังถูกลบไปแล้ว อย่าเปิดตัวแปรอีกครั้งโดยไม่มีขนาด Listener สำหรับส่วนแบ่งยูนิต
- **ความครอบคลุมของหน่วยต้องการทุกส่วนในเส้นทางการชำระเงินเดียว** แต่ละส่วนแบ่งหน่วยจะผสานการครอบคลุม V8 ของตัวเองเข้าเป็นบางส่วน และงาน `Coverage` จะพับ 16 บางส่วน (`docs/architecture/QUALITY_GATES.md`, "การครอบคลุมหน่วย: ผสานต่อส่วนแบ่ง") บางส่วนไม่มีหลักฐานการเปลี่ยนแปลง ดังนั้น `prepare-v8-coverage.mjs combine` ปฏิเสธการรวมบางส่วนภายใต้รูทการชำระเงินที่แตกต่างกัน (`partial-checkout-roots-differ`) เมื่อเปิดตัวแปร ส่วนแบ่งของคำขอดึงพื้นที่เก็บข้อมูลเดียวกันจะทำงานบนสล็อตที่โฮสต์เองภายใต้พาธ `_work` ของตัวเอง และการตรวจสอบ `Coverage` ของทุกคำขอดึงดังกล่าวจะล้มเหลวด้วยการปฏิเสธนั้น ก่อนที่จะเปิดตัวแปร ให้เปลี่ยน `ci.yml` เพื่อให้ส่วนแบ่งหน่วยยังคงโฮสต์อยู่ (ตัวแปรจะย้ายงาน Vitest ด้วย) หรือทำให้บางส่วนมีหลักฐานการแปลงที่ `combine` จำเป็นต้องฉายเค้าโครงหนึ่งไปยังอีกเค้าโครงหนึ่ง
- **ห้ามทำความสะอาด `/tmp` หรือ `_work` ด้วยมือในขณะที่นักวิ่งกำลังยุ่งอยู่** การตรวจสอบแล้วลบโดยมีช่องว่างระหว่างทั้งสองจะทำให้งาน Live Build สูญเสีย `_work` ในวันที่ 27-08-2026 ภารโรงทำการตรวจสอบและขนย้ายในขั้นตอนเดียว ปล่อยให้มัน
- การหยุดนักวิ่งกลางงานจะเป็นการยกเลิกงาน (สังเกตได้จากการแสดงสด): `systemctl stop` เฉพาะเมื่อผู้ฟังไม่มีลูก `Runner.Worker` — และทำมันในคำสั่งเดียว
- เวิร์กโฟลว์ต้องไม่จอดอาร์ติแฟกต์ใน `/tmp` (คือ RAM) ดาวน์โหลดไปที่ `$RUNNER_TEMP` (บนดิสก์ ต่อนักวิ่ง) — 1.3 GB `next-build` artefact ใช้เวลา 27–32 นาทีในการลงจอดบน tmpfs และ 2 นาทีในการอัปโหลดจากดิสก์
- `.15` VPS เป็น — ที่คล้ายคลึงกันเท่านั้น ไม่เคยรัน CI runners

## เลนที่โฮสต์ (นักวิ่งที่โฮสต์ GitHub)

พื้นที่เก็บข้อมูลเป็นขององค์กร `cheaper-inference` บน** ทีม** วางแผน:** 60 งานโฮสต์พร้อมกัน** แชร์โดยทุกพื้นที่เก็บข้อมูลในองค์กร ทุกการตรวจสอบ PR ทุกเวิร์กโฟลว์ที่ทริกเกอร์แบบพุช และการตั้งค่าเริ่มต้นของ CodeQL ตัวเลขด้านล่างวัดจาก** โปร** แผน (งานโฮสต์พร้อมกัน 40 งาน) วัดเมื่อวันที่ 10-10-2569 ระหว่างแคมเปญรวม (~ 10 merges/hour บน `release/v3.8.52`):** สร้างเวิร์กโฟลว์ 2,500 ครั้งใน 24 ชั่วโมง** 44 ดันไปที่สาขาใน 6 ชั่วโมง** มีงานโฮสต์ 106 งานอยู่ในคิว** ในขณะที่การตรวจสอบ PR รอเป็นเวลาหลายชั่วโมงและ PRs ถูกรวมเข้าด้วยกันโดยไม่มีสิ่งเหล่านั้น เวิร์กโฟลว์เก้าเวิร์กโฟลว์ดำเนินการทุกครั้งที่ผลักดันไปยังสาขา:

| ต่อการกดไปที่ `release/v*`                  | งานที่เป็นเจ้าภาพ | ผลลัพธ์ภายใต้พายุ                                              | ตั้งแต่ 10-10-2569                                                                          |
| ------------------------------------------- | ----------------: | -------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `ci.yml` (เมทริกซ์เต็ม)                     |         มากถึง 30 | ยกเลิกโดยการกดครั้งต่อไป 24 จาก 24 ในหนึ่งวัน                  | ไม่ได้เริ่มต้นด้วย `release/**` pushes (PR run + Release-Green)                             |
| `quality.yml`                               |                ~6 | ยกเลิกแล้ว 23 จาก 23                                           | ไม่ได้เริ่มต้นด้วยการพุช `release/**`                                                       |
| `Release-Green` `--quick`                   |                 0 | วิ่งบน `omni-build` ยกเลิก 97 จาก 100                          | สล็อต `omni-release` ไม่เคยถูกยกเลิก การรอดำเนินการพังทลายลง                                |
| `Lock released branch`, `OpenSSF Scorecard` |                 2 | หนึ่งคิวรันต่อการกด                                            | หนึ่งครั้งต่อการอ้างอิง (`tests/unit/build/hosted-lane-concurrency.test.ts`)                |
| `Release acceptance` (รายงานเงา)            |                 1 | หนึ่งโฮสต์ `npm ci` ต่อการพุช ไม่เคยยกเลิก                     | ตัวเลือก — ที่ไม่เปลี่ยนแปลงสำหรับตัวกรอง `paths:`                                          |
| `Publish to Docker Hub` → `Deploy to VPS`   |                 2 | ยกเลิกต่อการกด; ขา amd64 แข่งขันกับ `omni-build`               | ช่องทางการปรับใช้ของเจ้าของ — ไม่เปลี่ยนแปลง                                                |
| การตั้งค่าเริ่มต้นของ CodeQL (`dynamic`)    |                 4 | `javascript-typescript`, `actions`, `c-cpp`, `python` ต่อการกด | การตั้งค่า — ไม่เปลี่ยนแปลง ความปลอดภัยของรหัส → ; `c-cpp`/`python` ไม่ได้สแกนอะไรเลยที่นี่ |

`tests/unit/build/push-storm-diet.test.ts` ปักหมุด `main` -only push trigger ของ `ci.yml` และ `quality.yml` ผลข้างเคียง: Codecov ไม่ได้รับการอัปโหลดฐานต่อการเผยแพร่อีกต่อไป (ขั้นตอนนี้เป็นข้อมูลและ `continue-on-error`); ประตูความครอบคลุมใน repo และความคิดเห็น PR จะไม่ได้รับผลกระทบ

**ความจุที่โฮสต์เองมากขึ้นไม่สามารถแก้ไขคิวที่โฮสต์ได้** devbox (`devbox-vm-06-dev002`, 24 vCPU / 54 GB) สามารถโฮสต์รันเนอร์ได้ แต่เซสชันเอเจนต์เก็บโหลดไว้ที่ 20–26 แล้ว คอนเทนเนอร์เอเจนต์ไม่มี Docker daemon และเลนอิ่มตัวนั้นเป็นเลนที่โฮสต์ กล่อง `.113` ว่าง 71 GB และโหลด 5–8 ในเวลาเดียวกัน ข้อจำกัดของมันคืองบประมาณหน่วยความจำต่อผู้ฟังด้านบน (ผู้ฟังเพดาน 6 คน) ไม่ใช่ CPU คันโยกที่เหลือเป็นกระบวนการ: ลงจอดแคมเปญ PRs ผ่านคิว Mergify (`label=queue` แบทช์แชร์หนึ่ง `merge_group` CI run แทนที่จะเป็นหนึ่งครั้งต่อ PR บวกหนึ่งต่อการพุช) ตัดทอนภาษาการตั้งค่าเริ่มต้น CodeQL และกรอง `release-acceptance.yml` ตามไฟล์ที่อ่าน

> **19-11-2569: คิวผสาน Mergify ถูกยกเลิกแล้ว** (การตัดสินใจของเจ้าของ). `.mergify.yml` ไม่ได้กำหนดคิวอีกต่อไปและปฏิเสธคำสั่ง Mergify ที่รวมหรือเขียนคำขอดึงใหม่ Release PRs ถูกรวมเข้าด้วยกันด้วยมือภายใต้ชุดกฎของพื้นที่เก็บข้อมูล "Require green gates on the active release" (`Gate / CI` + `Gate / Quality`) จนกระทั่ง omni-queue ทำงานในโหมดแสดงสด และผ่าน omni-queue หลังจากนั้น ( [OMNI_QUEUE.md](./OMNI_QUEUE.md) ) คันโยก Mergify ด้านบนไม่มีอยู่แล้ว
