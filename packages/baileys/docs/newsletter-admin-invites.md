# Newsletter admin invitations

These methods are experimental because they rely on WhatsApp's internal MEX operations.

## Create and send an invitation

Creating the MEX invitation and sending the invitation message are separate steps:

```ts
const invite = await sock.newsletterCreateAdminInvite(newsletterJid, inviteeJid)
const metadata = await sock.newsletterMetadata('jid', newsletterJid)

await sock.sendMessage(inviteeJid, {
  newsletterAdminInvite: {
    jid: newsletterJid,
    name: metadata?.name ?? 'Channel',
    inviteExpiration: Number(invite.invite_expiration_time),
    caption: 'You are invited to help manage this channel.'
  }
})
```

The `inviteeJid` must identify the recipient's WhatsApp chat. Keep the returned expiration time; the invite message needs it.

## Pending invitations

```ts
const pending = await sock.newsletterPendingAdminInvites(newsletterJid)
```

## Accept or revoke

The invited account accepts the invitation:

```ts
await sock.newsletterAcceptAdminInvite(newsletterJid)
```

The channel owner can revoke a pending invitation:

```ts
await sock.newsletterRevokeAdminInvite(newsletterJid, inviteeJid)
```

## Admin information

```ts
const info = await sock.newsletterAdminInfo(newsletterJid)
```

This returns the admin count and the current viewer's admin profile/settings. It is not a complete list of all channel admins.

These operations have not yet been validated against a live WhatsApp channel. Do not treat a successful TypeScript build as proof that WhatsApp will accept every operation.
