# Stay on Sequoia

Perfil `.mobileconfig` mínimo para adiar upgrades major do macOS por até **90 dias** usando as chaves oficiais da Apple (`com.apple.applicationaccess`), mantendo atualizações minor e patches de segurança do macOS Sequoia.

## Mudanças neste fork

- Adicionado `<key>PayloadScope</key><string>System</string>` (obrigatório para políticas de atualização).
- UUIDs reais no `deferral-90days.mobileconfig` (pronto para instalar direto).
- Removidos `LaunchAgent`, `renew-sequoia-deferral.sh`, `install.sh` e `uninstall.sh` (reinstalar o perfil não estende o prazo de 90 dias, pois o contador parte da data de lançamento da Apple).

## Como instalar

```bash
open deferral-90days.mobileconfig
```

Depois aprove em **Ajustes do Sistema → Geral → Gerenciamento de Dispositivo** → **Stay on Sequoia: Major OS Deferral (90d)** → **Instalar**.

## Como remover

**Ajustes do Sistema → Geral → Gerenciamento de Dispositivo** → **Remover**.

## Limitação

A Apple limita `enforcedSoftwareUpdateMajorOSDeferredInstallDelay` a 90 dias a partir da data de lançamento de cada versão major. Sem MDM supervisionado, o sistema também pode exigir aprovação manual ao instalar o perfil.
