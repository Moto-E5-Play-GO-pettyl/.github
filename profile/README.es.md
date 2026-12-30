# Moto E5 Play Go `<pettyl>` Work

> 🌐 **Read this profile in English:** [README.md](https://github.com/Moto-E5-Play-GO-pettyl/.github/blob/main/profile/README.md)

**Kernel 3.18.71, LineageOS 17.1, TTL fix, Droidspaces y hotspot para el Motorola Moto E5 Play Go.**

[![KenKernel CI](https://github.com/Moto-E5-Play-GO-pettyl/KenKernel/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Moto-E5-Play-GO-pettyl/KenKernel/actions/workflows/ci.yml)
[![LineageOS 17.1 para pettyl](https://github.com/Moto-E5-Play-GO-pettyl/android_device_motorola_pettyl-rom/actions/workflows/build.yml/badge.svg)](https://github.com/Moto-E5-Play-GO-pettyl/android_device_motorola_pettyl-rom/actions/workflows/build.yml)
[![Última release de KenKernel](https://img.shields.io/github/v/release/Moto-E5-Play-GO-pettyl/KenKernel?label=KenKernel&color=brightgreen)](https://github.com/Moto-E5-Play-GO-pettyl/KenKernel/releases/latest)
[![Repositorios públicos](https://img.shields.io/badge/repos_p%C3%BAblicos-6-blue)](https://github.com/orgs/Moto-E5-Play-GO-pettyl/repositories)
![Kernel](https://img.shields.io/badge/Linux-3.18.71-orange)
![Dispositivo](https://img.shields.io/badge/dispositivo-pettyl%20%7C%20XT1920--19-lightgrey)

> ⚠️ **Antes de flashear nada:** haz copia de seguridad de tu partición `boot` y guarda una imagen
> `boot`/firmware stock que funcione. Un kernel o una imagen de arranque personalizados pueden
> impedir que el teléfono arranque o romper componentes del fabricante. Verifica siempre los
> `SHA256SUMS` de la release que descargues. Flashear es responsabilidad de quien lo hace.

---

## Índice

- [El dispositivo](#el-dispositivo)
- [Repositorios de la organización](#repositorios-de-la-organización)
- [KenKernel — kernel principal](#kenkernel--kernel-principal)
- [LineageOS 17.1 — `pettyl-rom`](#lineageos-171--pettyl-rom)
- [Moto-boot — TTL fix + Droidspaces (archivado)](#moto-boot--ttl-fix--droidspaces-archivado)
- [VirtualAP — hotspot](#virtualap--hotspot)
- [Stack técnico](#stack-técnico)
- [Cómo compilar](#cómo-compilar)
- [Reglas importantes](#reglas-importantes)
- [Enlaces rápidos](#enlaces-rápidos)

---

## El dispositivo

![Motorola Moto E5 Play GO](https://cdn2.gsmarena.com/vv/pics/motorola/motorola-moto-e5-play-android-go-edition-2.jpg "Motorola Moto E5 Play GO")

El **Motorola Moto E5 Play Go** (nombre clave **`pettyl`**, modelo XT1920-19) es el equipo sobre
el que gira todo el trabajo de esta organización: kernel, ROM, imágenes de arranque y hotspot.

| Componente | Especificación |
| :--- | :--- |
| SoC | Qualcomm MSM8917 Snapdragon 425 (también citado como MSM8917/MSM8937 en el árbol del kernel) |
| CPU | Quad-core 4×1.4 GHz Cortex-A53 |
| GPU | Adreno 308 |
| Memoria RAM | 1 GB |
| Almacenamiento | 16 GB |
| Batería | Li-Ion 2100 mAh |
| Pantalla | 5.34", 960 × 480 px, relación 18:9 |
| Cámara | 8 MP, flash LED |
| Android de fábrica | 8.0 (Oreo) |
| Kernel de fábrica | Linux 3.18.71 (código público Motorola `oreo-8.1.0-release-pettyl`) |
| Esquema de particiones | A-only (`/dev/block/bootdevice/by-name/boot`), imagen `boot` de 16 MiB |

Que un equipo de 1 GB de RAM y kernel 3.18 siga recibiendo comunidad en 2026 es justamente la
motivación del proyecto: **mantener vivo el hardware con software moderno y documentado**.

---

## Repositorios de la organización

Todo el trabajo vivo está en la organización **`Moto-E5-Play-GO-pettyl`**.
La cuenta antigua `Ken-perez` solo redirige: no se crea ni se pushea nada allí.

| Repositorio | Estado | Qué es |
| :--- | :--- | :--- |
| [`KenKernel`](https://github.com/Moto-E5-Play-GO-pettyl/KenKernel) | ✅ Principal · última release **v1.0.3** | Kernel Linux **3.18.71-KenKernel** personalizado para `pettyl`. Fork de `elmendezz/KenKernel`; incluye la carpeta `moto-boot/` con el antiguo repo Moto-boot integrado. |
| [`Moto-boot`](https://github.com/Moto-E5-Play-GO-pettyl/Moto-boot) | 📦 **Archivado** (ya no se pushea) | Antiguo hogar de las imágenes `boot` con TTL fix + Droidspaces. Su contenido vive ahora en `KenKernel/moto-boot/`; las releases TTL se conservan aquí. |
| [`android_device_motorola_pettyl-rom`](https://github.com/Moto-E5-Play-GO-pettyl/android_device_motorola_pettyl-rom) | ✅ Activo · rama `lineage-17.1` | Árbol de dispositivo/vendedor (`device/motorola/pettyl` + `vendor/motorola/pettyl`) para compilar **LineageOS 17.1** para `pettyl`. |
| [`VirtualAP`](https://github.com/Moto-E5-Play-GO-pettyl/VirtualAP) | ✅ Fork mantenido | App y motor de hotspot sobre `hostapd`: router real desde un Android rooteado, con túnel VPN, modo repetidor Wi-Fi y TTL fix. Fork de `ravindu644/VirtualAP`. |
| [`android_device_motorola_pettyl_sources`](https://github.com/Moto-E5-Play-GO-pettyl/android_device_motorola_pettyl_sources) | 📚 Referencia | Árbol base de fuentes de `pettyl`. **No confundir** con `pettyl-rom` (árbol de la ROM) ni con este `.github`. |
| [`.github`](https://github.com/Moto-E5-Play-GO-pettyl/.github) | ✅ Este perfil | El repositorio especial que muestra el perfil de la organización. |

### Mapa rápido: «¿qué descargo?»

| Quiero… | Voy a… |
| :--- | :--- |
| Un kernel flasheable por recovery (OrangeFox/TWRP) o Kernel Flasher | [Release v1.0.3 de KenKernel](https://github.com/Moto-E5-Play-GO-pettyl/KenKernel/releases/tag/v1.0.3-KenKernel) → `KenKernel-v1.0.3-pettyl-AnyKernel3.zip` |
| Una imagen `boot` lista para fastboot con TTL fix (± Magisk) | [Releases de Moto-boot](https://github.com/Moto-E5-Play-GO-pettyl/Moto-boot/releases) (RC1 · RC2 · RC3) |
| La ROM LineageOS 17.1 completa | [Releases de `pettyl-rom`](https://github.com/Moto-E5-Play-GO-pettyl/android_device_motorola_pettyl-rom/releases) |
| Compilar el kernel o la ROM desde cero | Las secciones [Cómo compilar](#cómo-compilar) de este perfil y el `README.es.md` de cada repo |

---

## KenKernel — kernel principal

![C](https://img.shields.io/badge/C-kernel%203.18.71-55555)
![GCC](https://img.shields.io/badge/AOSP%20GCC-4.8%20arm--eabi--yellow)
![Release](https://img.shields.io/github/v/release/Moto-E5-Play-GO-pettyl/KenKernel?label=%C3%BAltima%20release&color=brightgreen)

Kernel Linux **3.18.71-KenKernel** para el Moto E5 Play Go (`pettyl`, MSM8917/MSM8937), basado en
el código público de Motorola para `oreo-8.1.0-release-pettyl` (vía el espejo
`elmendezz/android_kernel_motorola_pettyl`). Documentación vigente en español:
[`README.es.md`](https://github.com/Moto-E5-Play-GO-pettyl/KenKernel/blob/main/README.es.md)
(el `README.md` en inglés está desactualizado).

### Qué lo diferencia del kernel stock

| Característica | Detalle |
| :--- | :--- |
| Base | Linux `3.18.71-KenKernel`, compilado con **AOSP GCC 4.8 `arm-eabi-`** — el mismo compilador que el kernel stock. **GCC 4.8 es obligatorio para que arranque**: las v1.0.0–v1.0.2 compiladas con GCC 8.3 no llegaron a bootear en hardware. |
| Configuración alineada con stock (v1.0.3) | Gobernador `performance` por defecto (los seis gobernadores siguen integrados), sin `CONFIG_CPU_THERMAL` ni emulación térmica, y descompresión de initramfs `gzip/bzip2/lzma` como el stock. Esto corrigió el bloqueo en el arranque observado en el teléfono. |
| F2FS legacy | `fs/f2fs` sincronizado con la variante legacy de Motorola/LineageOS: `CONFIG_F2FS_RESERVED_SPACE=y` y arreglo de concurrencia de `add_free_nid()` en `node.c`. |
| TTL (`CONFIG_NETFILTER_XT_TARGET_HL=y`) | Habilita el ajuste del TTL para compartir conexión saltando el conteo del operador: es la pieza de la que dependen las imágenes Moto-boot y el fallback TTL de VirtualAP. |
| Controles en caliente (`CONFIG_KENKERNEL_LIVE=y`) | Directorio sysfs solo-root en `/sys/kernel/kenkernel`: `version`, `release`, `selinux_mode` (enforcing/permissive en caliente) y `wifi_profile` (`balanced` / `powersave` / `performance` para cfg80211). |
| Compatibilidad WLAN stock | Ruta de compatibilidad en `kernel/module.c` **limitada** a los módulos stock `wlan`/`pronto_wlan`, cuyos CRC de `genksyms` no coinciden con el código público (174 de 289 CRC coinciden; 115 difieren). El resto de módulos sigue con `CONFIG_MODVERSIONS` estricto. Sin esta ruta, el Wi-Fi stock no cargaría. |
| Defconfig propia | `arch/arm/configs/kenkernel_pettyl_defconfig`, derivada del `.config` stock: conserva `LOCALVERSION="-KenKernel"`, `LOCALVERSION_AUTO` desactivado, `NETFILTER_XT_TARGET_HL=y`, `KENKERNEL_LIVE=y`, `F2FS_RESERVED_SPACE=y`, gobernador `performance` y sin `CPU_THERMAL`. |

> 📌 **Nota conocida:** `include/linux/kenkernel.h` aún declara `KENKERNEL_VERSION "1.0.0"`,
> así que `/sys/kernel/kenkernel/version` puede mostrar `1.0.0` aunque estés en la v1.0.3.
> **Manda el tag de la release.**

### Artefactos de la release (v1.0.3)

| Asset | Para qué sirve |
| :--- | :--- |
| `KenKernel-v1.0.3-pettyl-AnyKernel3.zip` | ZIP flasheable (OrangeFox/TWRP/Kernel Flasher). Lleva el **`Image` crudo** del kernel —¡no `zImage`!— más `dt.img`, y su MagiskBoot v30.7 fijado recomprime la imagen dentro del envoltorio zImage stock. Solo reemplaza kernel y `dt.img`; conserva ramdisk, cmdline y módulos del fabricante. |
| `KenKernel-v1.0.3-pettyl-zImage` | `zImage` ARM compilado, para inspección o uso manual. |
| `KenKernel-v1.0.3-pettyl-dt.img` | Imagen QCDT de device-trees. |
| `KenKernel-v1.0.3-pettyl_defconfig` | Configuración completa usada en la compilación. |
| `SHA256SUMS` | Sumas SHA-256 de todo lo anterior. ¡Verifícalas siempre! |

Versiones publicadas: `v1.0.0-KenKernel` · `v1.0.1-KenKernel` · `v1.0.2-KenKernel` · **`v1.0.3-KenKernel`** (actual).

<details>
<summary>⚠️ Historia que no hay que repetir: el ZIP <code>v1.0.0</code> y MagiskBoot v31.1</summary>

El primer ZIP de AnyKernel3 falló en OrangeFox con `Splitting image failed. Aborting...` porque el
`magiskboot` de **Magisk v31.1 rechazaba el `zImage` stock de `pettyl`** (`invalid gzip header`).
Los assets se reconstruyeron con el MagiskBoot de **Magisk v30.7** fijado de AnyKernel3 y con el
`Image` crudo en lugar de `zImage` dentro del ZIP. Si tu ZIP es anterior a esa corrección,
descárgalo de nuevo y contrasta su SHA-256 con `SHA256SUMS`.

Además: meter un `zImage` ya compilado en la ruta de repack produciría una **doble capa gzip**
y un kernel que no arranca. El ZIP siempre lleva el `Image` crudo.

</details>

### Integración continua

| Workflow | Disparador | Qué hace |
| :--- | :--- | :--- |
| `.github/workflows/ci.yml` | Push a `main`, PRs y manual | Descarga y verifica (SHA-256) AOSP GCC 4.8, comprueba perfil alineado con stock compila con `gcc version 4.8`, calcula la siguiente versión `vX.Y.Z-KenKernel`, compila, empaqueta el AnyKernel3, verifica con `check-dist.sh` y —en pushes a `main`— **publica una release nueva automáticamente**. |
| `.github/workflows/release.yml` | Push de tag `v*` | Publica los assets verificados en la release de ese tag. |

> 🚨 **Ojo al pushear:** un push a `main` de KenKernel (incluso solo de docs) puede crear una
> release y un tag nuevos. Para cambios que no deben publicar release, usar `[skip ci]`.

---

## LineageOS 17.1 — `pettyl-rom`

![Motorola Moto E5 Play GO](https://github.com/user-attachments/assets/565a3313-7d59-4df9-a8a0-0e5582f25d86)

Árbol de dispositivo y vendedor para llevar **LineageOS 17.1** a `pettyl`:

- **Device tree:** `device/motorola/pettyl`
- **Vendor tree:** `vendor/motorola/pettyl`
- **Rama por defecto:** `lineage-17.1`

```sh
repo init -u https://github.com/LineageOS/android.git -b lineage-17.1 --depth=1 --git-lfs
repo sync -c -j$(nproc --all) --force-sync --no-clone-bundle --no-tags
source build/envsetup.sh
lunch lineage_pettyl-userdebug
mka bacon -j$(nproc --all)
```

### Releases de la ROM

| Release | Contenido |
| :--- | :--- |
| `lineage-17.1-20261227-UNOFFICIAL-pettyl` | Primera build publicada (2026-12-27). |
| `lineage-17.1-20261227-UNOFFICIAL-pettyl-v2` | Corregida: sin `compatibility.zip`. |
| **`lineage-17.1-20261227-UNOFFICIAL-pettyl-v3`** | Corregida: sin `compatibility.zip` ni erase/BLKDISCARD. Assets: ZIP de la ROM (~536 MB), `boot.img`, `boot-diag-ofoxkernel-pettyl.img` y `SHA256SUMS`. |

---

## Moto-boot — TTL fix + Droidspaces (archivado)

> 📦 `Moto-boot` está **archivado**: su contenido (workflow, tools, docs e imagen `boot` de
> referencia — 17 archivos) se integró en la carpeta **`KenKernel/moto-boot/`**.
> Este repo conserva las releases, que **no deben sobreescribirse jamás** (son tags cerrados).

Imágenes `boot` de **16 MiB** para `pettyl` / XT1920-19 con Linux 3.18.71 ARM32, Android 10 /
LineageOS 17.1, **TTL fix** y soporte **Droidspaces**, en variantes stock y KenKernel, con y sin
Magisk v30.7 integrado.

| Release | Assets | Qué fue |
| :--- | :---: | :--- |
| `v1.0.0-ttl-rc1` | 14 | Primera RC: variantes KenKernel y stock+HL. Probada en hardware. |
| `v1.0.0-ttl-rc2` | 18 | Versión de kernel visible + Magisk 30.7. Probada en hardware. |
| `v1.0.0-ttl-rc3` | 22 | TTL fix + soporte Droidspaces completo (fragmento de config, docs, parches y layouts). **Publicada y verificada en CI** (`SHA256SUMS`, configs, cabeceras, Magisk), **pero aún no probada en teléfono físico**: no afirmamos que arranque sin confirmación en hardware. |

Cada release incluye las cuatro imágenes (`boot-stock-original`, `boot-stock-ttl`,
`boot-kenkernel-ttl`, y sus variantes `…-magisk30.7`), los `.config` usados, los diffs de
configuración, `droidspaces.fragment`, `DROIDSPACES.es.md`, `README-TTL.es.md`,
`RELEASE_NOTES-TTL-rcN.es.md`, `build-info.txt` y `SHA256SUMS`.

<details>
<summary>🧰 Cómo se construye una imagen Moto-boot (resumen técnico)</summary>

1. El workflow (manual, `workflow_dispatch`) clona KenKernel en un tag fijo, aplica el parche
   `tools/patches/0001-xt_qtaguid-avoid-dev_get_stats.patch` (adaptación a 3.18 del parche 01 de
   Droidspaces: evita un panic en `iface_stat_fmt` dejando las estadísticas de interfaz en cero),
   fusiona `tools/droidspaces.fragment` con `tools/apply_kconfig_fragment.py`, valida la config
   resuelta por Kconfig **antes** de compilar y la extraída del `zImage` **después**, compila con
   AOSP GCC 4.8 y empaqueta.
2. `tools/repack_boot.py` conserva del stock la cabecera (solo cambia `kernel_size`), la cmdline,
   el ramdisk y el DTB/QCDT, y rellena con `0xFF` hasta 16 MiB. En las imágenes con Magisk solo
   cambian ramdisk, `ramdisk_size` e `id`: kernel, DTB y cmdline son idénticos a la variante TTL.
3. `tools/patch_magisk.py` extrae `magiskboot` del APK oficial de **Magisk v30.7** y lo ejecuta con
   `qemu-arm-static`. (Los binarios `magiskboot_v28/v30.7` sueltos en la raíz del repo viejo no
   los usa nadie: no tomarlos como fuente.)
4. El sello de tiempo de compilación es fijo —
   `KBUILD_BUILD_TIMESTAMP="Sat Dec 26 12:00:00 UTC 2026"` — porque Android 10 muestra
   «No disponible» si `uname.version` no encaja con el regex de día de semana
   (`tools/check_kernel_version.py`); el banner debe quedar
   `#1 SMP PREEMPT Sat Dec 26 12:00:00 UTC 2026`, sin sufijo `+`. Versiones esperadas:
   `3.18.71-stock-ttl` y `3.18.71-KenKernel`.

> ⚠️ El workflow quedó como copia exacta en `KenKernel/moto-boot/.github/workflows/build.yml`,
> pero GitHub solo ejecuta workflows de `.github/workflows/` en la raíz: está inactivo.
> Para reactivarlo hay que moverlo, adaptar rutas y decidir a qué repo publica. Y cuidado:
> hace `gh release upload --clobber` — apuntar a un tag viejo **sobrescribiría assets ya
> publicados**. Una release nueva siempre lleva tag, título, notas y artefacto nuevos.

</details>

<details>
<summary>🐳 Droidspaces sobrio en kernel 3.18: qué funciona y qué no</summary>

`droidspaces.fragment` es el contrato de **Droidspaces v7.6.0** para este kernel. Las limitaciones
de 3.18 son esperadas y **no son fallos**:

- ❌ Sin `--pids-limit`, sin contenedores no privilegiados, sin cgroup v2, sin namespace de cgroup,
  sin API de montaje nueva → `rootless` no aplica y `droidspaces check` muestra en amarillo
  *Cgroup v2*, *Cgroup namespace*, *New mount API* y *Process limit*.
- ❌ `systemd` 258+ no arranca sobre 3.18: usar OpenRC (Alpine/Artix/Gentoo) o systemd ≤ 257.
- ❌ El parche 02 de Droidspaces (prefijo de cgroup) no aplica: toca cgroup v2 y 3.18 solo tiene v1.
- ✅ `CONFIG_ANDROID_PARANOID_NETWORK` se desactiva **a propósito**: Droidspaces lo exige para dar
  red a los contenedores (quita el filtro de sockets por `aid_inet`/`net_raw`/`net_admin`); la
  implicación está documentada en `docs/DROIDSPACES.es.md`.
- ✅ `CONFIG_NETFILTER_XT_MATCH_OWNER` debe quedar **desactivado**: `XT_QTAGUID=y` depende de ello.
- ✅ Equivalencias reales en 3.18: `IP_NF_TARGET_MASQUERADE`/`IP6_NF_TARGET_MASQUERADE`,
  `NETFILTER_XT_TARGET_REDIRECT` y `NF_CT_NETLINK` (no existen `CONFIG_CGROUP_PIDS`,
  `NF_NAT_REDIRECT` ni `NF_CONNTRACK_NETLINK`).

</details>

---

## VirtualAP — hotspot

Fork de [`ravindu644/VirtualAP`](https://github.com/Moto-E5-Play-GO-pettyl/VirtualAP): convierte un
teléfono Android rooteado en un **router real** — hotspot con `hostapd`, túnel VPN, modo repetidor
Wi-Fi y pasarela estática, todo desde un APK de ~7 MB.

- En kernel 3.18 no hay eBPF TC, así que su TTL fix usa el **fallback `iptables` mangle** y depende
  de `CONFIG_NETFILTER_XT_TARGET_HL=y` (¡por eso KenKernel lo trae activo!); el TTL 1 «upstream»
  solo existe por la vía eBPF en kernels nuevos.
- Antes de tocar este repo, leer su `AGENTS.md` (es vinculante): C estático con musl, `minSdk=26`,
  sin dependencias nuevas, commits con `git commit -s` y prefijos convencionales
  (`app:`, `backend:`, `fix:`, `scripts:`, `ci:`, `docs:`…), versión solo con `make bump NEW=x.y.z`.

```sh
./scripts/build-static.sh [aarch64] [armhf]   # Docker: hostapd/dnsmasq desde externals/
make aarch64 armhf                            # o directamente:
make check                                    # tests netlink (requieren root)
./build.sh [release]                          # desde Android/
```

---

## Stack técnico

![C](https://img.shields.io/badge/C-kernel%20y%20VirtualAP-00599C?logo=c&logoColor=white)
![Python](https://img.shields.io/badge/Python-tools%20de%20build-3776AB?logo=python&logoColor=white)
![Shell](https://img.shields.io/badge/Shell-scripts%20de%20build%20y%20CI-4EAA25?logo=gnu-bash&logoColor=white)
![Makefile](https://img.shields.io/badge/Makefile-Kbuild%20%2F%20Kconfig-02303A)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-CI%20%2F%20releases-2088FF?logo=githubactions&logoColor=white)
![AOSP GCC 4.8](https://img.shields.io/badge/AOSP%20GCC-4.8%20arm--eabi--yellow)
![Magisk](https://img.shields.io/badge/Magisk-v30.7-00A98F)
![LineageOS](https://img.shields.io/badge/LineageOS-17.1-167545?logo=lineageos&logoColor=white)

- **Lenguajes:** C (el grueso de KenKernel), ensamblador ARM, Makefile/Kconfig, Python (parcheo,
  reempaquetado y verificadores de Moto-boot), Shell (scripts de build, CI y de la ROM).
- **Toolchains:** AOSP GCC 4.8 `arm-eabi-` (obligatorio en kernel stock/Moto-boot; el árbol también
  compila con ARM GNU 8.3-2019.03 gracias a parches de compatibilidad, pero **con GCC 8.3 el
  kernel no arrancaba en el teléfono**).
- **Empaquetado:** AnyKernel3 + MagiskBoot v30.7 fijado (SHA-256 del binario y del tarball del
  compilador verificados en CI), `repack_boot.py` a 16 MiB con relleno `0xFF`.

---

## Cómo compilar

<details>
<summary>🧱 KenKernel (desde la raíz del repo)</summary>

```sh
export CROSS_COMPILE="$HOME/toolchains/arm-eabi-4.8/bin/arm-eabi-"
export PATH="$(dirname "$CROSS_COMPILE"):$PATH"

./kenkernel/scripts/build-kenkernel.sh     # → out/arch/arm/boot/zImage (+ Image crudo)
./kenkernel/scripts/package-anykernel.sh   # → ZIP AnyKernel3 + assets + SHA256SUMS en kenkernel/dist/
./kenkernel/scripts/check-dist.sh kenkernel/dist 1.0.3   # verifica SHA, estructura y que el ZIP lleve Image crudo
```

Comprobación manual útil:

```sh
export ARCH=arm
export LOCALVERSION=""
make O=out CC="${CROSS_COMPILE}gcc" kenkernel_pettyl_defconfig
make O=out CC="${CROSS_COMPILE}gcc" -j"$(nproc)" zImage
scripts/extract-ikconfig out/arch/arm/boot/zImage | grep -E 'KENKERNEL|F2FS_RESERVED|CPU_FREQ_DEFAULT_GOV|CPU_THERMAL'
```

Requisitos: Linux (probado en Ubuntu 24.04), GCC del host, `bc`, `bison`, `flex`, Python 3 y
herramientas estándar de kernel. El `dt.img` de empaquetado ya viene precompilado en
`kenkernel/prebuilt/dt.img`.

</details>

<details>
<summary>📱 LineageOS 17.1 para pettyl (`pettyl-rom`)</summary>

```sh
repo init -u https://github.com/LineageOS/android.git -b lineage-17.1 --depth=1 --git-lfs
repo sync -c -j$(nproc --all) --force-sync --no-clone-bundle --no-tags
source build/envsetup.sh
lunch lineage_pettyl-userdebug
mka bacon -j$(nproc --all)
```

Necesitas además el kernel KenKernel integrado en el árbol de dispositivo para los builds
completos (los ZIPs de la release ya lo traen).

</details>

<details>
<summary>🔥 Imágenes boot TTL / Droidspaces (Moto-boot)</summary>

El flujo completo vive en `KenKernel/moto-boot/` (`tools/` + workflow manual): parche
`xt_qtaguid`, fusión de `droidspaces.fragment`, validación de config con
`tools/check_kernel_config.py`, compilación GCC 4.8, reempaquetado con `repack_boot.py` a 16 MiB,
integración opcional de Magisk v30.7 con `patch_magisk.py` y publicación de la prerelease.
Recuerda: **nunca reutilizar** los tags `v1.0.0-ttl-rc1/rc2/rc3` — el workflow sube assets con
`--clobber` y sobrescribiría releases ya publicadas.

</details>

---

## Reglas importantes

Estas reglas nacieron de errores reales durante el desarrollo; son la ley en esta organización:

1. **Backup primero.** Nada de flashear sin copia de la partición `boot` stock a mano.
2. **GCC 4.8 manda.** El kernel de `pettyl` solo arranca fiable con AOSP GCC 4.8 `arm-eabi-`.
3. **El ZIP lleva `Image` crudo, nunca `zImage`** (doble gzip = no arranca). MagiskBoot **v30.7**
   fijado; v31.1 rompe el reempaquetado del `zImage` stock de este equipo.
4. **No tocar releases publicadas.** Moto-boot publica con `--clobber`: tag nuevo siempre.
   Y un push a `main` de KenKernel publica release automática — si no toca, `[skip ci]`.
5. **No reutilizar tags viejos** (`v1.0.0-ttl-rc1/rc2/rc3`, `v1.0.x-KenKernel`) para artefactos nuevos.
6. **Timestamp de build fijo** en Moto-boot (`Sat Dec 26 12:00:00 UTC 2026`): sin él, Android 10
   oculta la versión del kernel.
7. **Droidspaces 3.18:** no activar `CONFIG_NETFILTER_XT_MATCH_OWNER` (rompe QTAGUID) ni reactivar
   `CONFIG_ANDROID_PARANOID_NETWORK` sin actualizar la documentación; no inventar opciones Kconfig
   que no existen en 3.18.
8. **No afirmar soporte en hardware sin probarlo.** La RC3 de Moto-boot está verificada en CI,
   pero pendiente de prueba en teléfono físico.
9. **Verifica siempre `SHA256SUMS`** antes y después de descargar cualquier asset.
10. **La cuenta es la organización.** Nada nuevo en la cuenta antigua `Ken-perez`: solo redirige.

---

## Enlaces rápidos

| Recurso | Enlace |
| :--- | :--- |
| 🚀 KenKernel — última release | <https://github.com/Moto-E5-Play-GO-pettyl/KenKernel/releases/latest> |
| 🧱 KenKernel v1.0.3 (tag) | <https://github.com/Moto-E5-Play-GO-pettyl/KenKernel/releases/tag/v1.0.3-KenKernel> |
| 📱 LineageOS 17.1 — última release | <https://github.com/Moto-E5-Play-GO-pettyl/android_device_motorola_pettyl-rom/releases> |
| 🔥 Moto-boot — releases TTL/Droidspaces | <https://github.com/Moto-E5-Play-GO-pettyl/Moto-boot/releases> |
| 📶 VirtualAP | <https://github.com/Moto-E5-Play-GO-pettyl/VirtualAP> |
| 📚 Fuentes base de pettyl | <https://github.com/Moto-E5-Play-GO-pettyl/android_device_motorola_pettyl_sources> |
| 💬 Comunidad en Telegram | <https://t.me/motoe5playgodev> |

---

## Créditos y procedencia

- **Motorola Mobility LLC** — código público del kernel `oreo-8.1.0-release-pettyl`
  (`MotorolaMobilityLLC/kernel-msm` y `motorola-kernel`).
- **`elmendezz`** — espejo base del kernel (`android_kernel_motorola_pettyl`), mantenedor del dispositivo en LineageOS.
- **LineageOS Project** — Android 17.1 (rama `lineage-17.1`) y variante F2FS legacy usada en la v1.0.3.
- **`ravindu644`** — VirtualAP original.
- **AnyKernel3 / Magisk** — empaquetado flasheable e integración de Magisk v30.7.
- **Droidspaces** — contrato de configuración de contenedores para kernel 3.18 documentado en Moto-boot.

---

<sub>Perfil de la organización <b>Moto E5 Play Go &lt;pettyl&gt; Work</b> · Moto E5 Play Go (`pettyl`, XT1920-19) ·
KenKernel 3.18.71 · LineageOS 17.1 · TTL fix · Droidspaces · VirtualAP — documentación en español. Hecho con GCC 4.8 y mucho cariño por hardware modesto. 📱</sub>
