# Stay on Sequoia

[English](#english) | [Português (BR)](#português-br)

---

## English

Minimal `.mobileconfig` profile to defer major macOS upgrades for up to **90 days** using Apple's official keys (`com.apple.applicationaccess`), while keeping macOS Sequoia minor updates and security patches.

### Changes in this fork

- Added `<key>PayloadScope</key><string>System</string>` (required for software update policies).
- Real UUIDs baked into `deferral-90days.mobileconfig` (ready to install directly).
- Removed `LaunchAgent`, `renew-sequoia-deferral.sh`, `install.sh`, and `uninstall.sh` (reinstalling the profile does not extend the 90-day window, since Apple counts from the OS release date).

### Install / Reinstall

One-liner (downloads from this fork and opens System Settings):

```bash
curl -fsSL https://raw.githubusercontent.com/wenderson-cmp/stay-on-sequoia/master/deferral-90days.mobileconfig -o /tmp/stay-on-sequoia.mobileconfig && open /tmp/stay-on-sequoia.mobileconfig && open "x-apple.systempreferences:com.apple.preferences.configurationprofiles"
```

Or manually: download `deferral-90days.mobileconfig`, double-click it, and approve in **System Settings → General → Device Management** → **Stay on Sequoia: Major OS Deferral (90d)** → **Install**.

### Remove

**System Settings → General → Device Management** → **Stay on Sequoia: Major OS Deferral (90d)** → **Remove**.

### Limitations

- Apple caps `enforcedSoftwareUpdateMajorOSDeferredInstallDelay` at **90 days from each major release date**.
- Reinstalling the profile does **not** extend the 90-day limit for a release already older than 90 days (it only reapplies the policy after removal or on another Mac).
- Without MDM supervision, macOS requires manual approval to install the profile.

---

## Português (BR)

Perfil `.mobileconfig` mínimo para adiar upgrades major do macOS por até **90 dias** usando as chaves oficiais da Apple (`com.apple.applicationaccess`), mantendo atualizações minor e patches de segurança do macOS Sequoia.

### Mudanças neste fork

- Adicionado `<key>PayloadScope</key><string>System</string>` (obrigatório para políticas de atualização).
- UUIDs reais já definidos no `deferral-90days.mobileconfig` (pronto para instalar direto).
- Removidos `LaunchAgent`, `renew-sequoia-deferral.sh`, `install.sh` e `uninstall.sh` (reinstalar o perfil não estende o prazo de 90 dias, pois a Apple conta a partir da data de lançamento da versão).

### Instalar / Reinstalar

Comando em linha única (baixa deste fork e abre os Ajustes do Sistema):

```bash
curl -fsSL https://raw.githubusercontent.com/wenderson-cmp/stay-on-sequoia/master/deferral-90days.mobileconfig -o /tmp/stay-on-sequoia.mobileconfig && open /tmp/stay-on-sequoia.mobileconfig && open "x-apple.systempreferences:com.apple.preferences.configurationprofiles"
```

Ou manualmente: baixe `deferral-90days.mobileconfig`, dê duplo clique e aprove em **Ajustes do Sistema → Geral → Gerenciamento de Dispositivo** → **Stay on Sequoia: Major OS Deferral (90d)** → **Instalar**.

### Remover

**Ajustes do Sistema → Geral → Gerenciamento de Dispositivo** → **Stay on Sequoia: Major OS Deferral (90d)** → **Remover**.

### Limitações

- A Apple limita `enforcedSoftwareUpdateMajorOSDeferredInstallDelay` a **90 dias a partir da data de lançamento** de cada versão major.
- Reinstalar o perfil **não** estende o prazo de 90 dias de uma versão lançada há mais de 90 dias (apenas reaplica a política se foi removido ou em outro Mac).
- Sem MDM supervisionado, o macOS exige aprovação manual para instalar o perfil.
