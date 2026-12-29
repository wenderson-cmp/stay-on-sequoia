# Stay on Sequoia

[English](#english) | [Português (BR)](#português-br)

---

## English

> **Status: Does not work on unsupervised Macs after the 90-day window (tested on macOS 15.8.5 / macOS 27.3.1).** Apple counts the 90-day deferral from the initial `.0` major release date and ignores deferral enforcement on manually installed (non-MDM/DEP) profiles. Kept here for reference only.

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

### Real-world findings & limitations (tested on macOS 15.8.5)

- **The 90-day cap starts from the initial major release (e.g., `27.0`), not point updates (e.g., `27.3.1`).** Once the `.0` release is older than 90 days, the major upgrade reappears even if a newer patch release just came out.
- **Unsupervised Macs (no MDM/DEP) may ignore deferral enforcement** even when the profile is properly applied in Managed Preferences (`_manualProfile = 1`, `PayloadScope = System`).
- **User-level `defaults write` overrides also had no effect on macOS 15.8.5** (`MajorOSUserNotificationDate`, `UserNotificationDate`, `AvailableUpdatesNotificationCountKey = 0`, and `AttentionPrefBundleIDs` for both `com.apple.preferences.softwareupdate` and `com.apple.Software-Update-Settings.extension`).
- Reinstalling the profile does **not** extend the 90-day limit for a release already past that window.
- Without MDM supervision, macOS requires manual approval to install the profile.
- Avoid workarounds that modify `MobileAssetAssetAudience` or block `gdmf.apple.com` in `/etc/hosts`, as they can also break Sequoia security updates.
- **What still works safely:** keep automatic downloads disabled in System Settings (`AutomaticDownload = 0`) so the major upgrade is not downloaded automatically.

---

## Português (BR)

> **Status: Não funciona em Macs não supervisionados após a janela de 90 dias (testado no macOS 15.8.5 / macOS 27.3.1).** A Apple conta os 90 dias a partir do lançamento da versão `.0` e ignora a restrição em perfis manuais (sem MDM/DEP). Mantido apenas para referência.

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

### Constatações e limitações reais (testado no macOS 15.8.5)

- **O limite de 90 dias conta a partir do lançamento da versão major inicial (ex.: `27.0`), não dos patches (ex.: `27.3.1`).** Quando a `.0` passa de 90 dias, o upgrade volta a aparecer mesmo com um patch recente.
- **Macs não supervisionados (sem MDM/DEP) podem ignorar o adiamento** mesmo com o perfil corretamente aplicado em `Managed Preferences` (`_manualProfile = 1`, `PayloadScope = System`).
- **Overrides de usuário via `defaults write` também não surtiram efeito no macOS 15.8.5** (`MajorOSUserNotificationDate`, `UserNotificationDate`, `AvailableUpdatesNotificationCountKey = 0` e `AttentionPrefBundleIDs` tanto para `com.apple.preferences.softwareupdate` quanto `com.apple.Software-Update-Settings.extension`).
- Reinstalar o perfil **não** estende o prazo de 90 dias de uma versão que já passou dessa janela.
- Sem MDM supervisionado, o macOS exige aprovação manual para instalar o perfil.
- Evite soluções que alteram `MobileAssetAssetAudience` ou bloqueiam `gdmf.apple.com` no `/etc/hosts`, pois podem quebrar patches de segurança do Sequoia.
- **O que funciona com segurança:** manter o download automático desativado nos Ajustes do Sistema (`AutomaticDownload = 0`) para evitar que o upgrade major seja baixado automaticamente.
