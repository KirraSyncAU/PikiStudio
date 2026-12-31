# Account & password recovery — PikiStudio

PikiStudio is local-first and needs no account, so there is no app password to recover and **no backdoor or default/master password**.

If you connect it to KirraNAS, sign-in and recovery are handled by KirraNAS Gatekeeper/SSO:

1. **Recovery codes** — shown once at KirraNAS setup in an in-app modal. Copy, download or print them and store them securely; tick “I have saved these recovery codes” to continue. Each code works once.
2. **Two-factor authentication (TOTP)** — set it up in Settings → Account security; backup codes cover a lost phone.
3. **NAS admin reset** — a KirraNAS admin can reset a user from the NAS portal.
4. **Owner console recovery** — with physical/console/SSH access to your own NAS, follow the KirraNAS account-recovery guide.
5. **Lockout & audit** — repeated failed sign-ins lock the account for a cooling-off period; resets clear sessions and are audit-logged.

Never share recovery codes in chat, screenshots or email. If codes are ever shown to anyone, regenerate them immediately in Settings → Account security.

*Security first: PikiStudio follows the KirraSyncAU Build SOP, aligned with the ACSC Essential Eight (design standard, not formal certification).*
