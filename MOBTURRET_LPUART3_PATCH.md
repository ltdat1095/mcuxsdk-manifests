# MobTurret LPUART3 1 Mbaud — SDK patch tracking

The MobTurret project (https://github.com/ltdat1095/mobturret) needs
the MCUXpresso SDK's `fsl_lpuart.c` patched for 1 Mbaud baud on
i.MX93 M33 (LPUART3 with 24 MHz source clock).

## The patch

```
--- a/drivers/lpuart/fsl_lpuart.c
+++ b/drivers/lpuart/fsl_lpuart.c
@@ LPUART_Init search loop ...
     }
+
+    /* MobTurret workaround: SDK's baud search produces wrong SBR/OSR
+     * for 24 MHz + 1 Mbaud on i.MX93 M33 (yields SBR=1028, OSR=0).
+     * Hardcode correct values: BAUD = (23 << 24) | 1 = 0x17000001. */
+    if (srcClock_Hz == 24000000U && config->baudRate_Bps == 1000000U)
+    {
+        osr = 24U; sbr = 1U; baudDiff = 0U;
+    }
@@ ...
+    /* Same workaround in LPUART_SetBaudRate */
```

Plus four `#if 0 / * MobTurret: ... * / #endif` wrappers around
struct/enum references that don't exist in i.MX93's `lpuart_config_t`
(`inverseTxd`, `enableTxRTS`, `txRtsPolarity`, `kLPUART_RtsPolarityLow`).

## State of NXP contribution

The NXP MCUXpresso SDK repository
(https://github.com/nxp-mcuxpresso/mcuxsdk) says:
> "The contribution is not open now, will open soon."
> (from mcuxsdk-manifests/README.md)

## Tracking in MobTurret

The full patch file is in:
`mobturret/gun_bot/m33_firmware/gun_controller/fork-snapshots/nxp-zephyr-fork/0001-fsl_lpuart-1mbaud-baud-override.patch`

And the patched version of `fsl_lpuart.c` is at:
`mobturret/gun_bot/m33_firmware/gun_controller/fork-snapshots/nxp-zephyr-fork/fsl_lpuart.c.patched`

Once NXP opens contributions, this patch should be sent upstream as
a GitHub PR against `nxp-mcuxpresso/mcuxsdk`.

## MobTurret's local workaround

Until the SDK is fixed upstream, MobTurret applies this patch to a
local fork of `nxp-zephyr/zephyr` (which vendors the MCUXpresso SDK
at `modules/hal/nxp/mcux/mcux-sdk-ng/drivers/lpuart/fsl_lpuart.c`).

The forked Zephyr also has a `lpuart3` device tree node added
(upstream commit pending — see `mobturret-forks/zephyr` branch
`mobturret/imx93-evk-m33-lpuart3`).
