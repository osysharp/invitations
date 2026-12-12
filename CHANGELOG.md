# Osysharp.Invitations — changes

## 3.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `AcceptInvitation(invitation)` → `invitation.Accept()`
  - `AcceptInvitationById(…)` → `Invitation.AcceptById(…)`
  - `AskToJoinAs(…)` → `InvitationAddress.AskToJoinAs(…)`
  - `InvitationByKey(…)` → `InvitedView.Read(…)`
  - `Invite(…)` → `Invitation.Invite(…)`
  - `InvitedInto(invitation)` → `invitation.InvitedInto()`
  - `JoinByInvitation(…)` → `Invitation.JoinByLink(…)`
  - `JoinByInvitationAs(…)` → `InvitationAddress.JoinByLink(…)`
  - `MyInvitationViews()` → `InvitationView.Mine()`
  - `MyInvitations()` → `Invitation.Mine()`
  - `ProvenAddress(…)` → `InvitationAddress.ProvenEmail(…)`
  - `ResendInvitation(invitation)` → `invitation.Resend()`
  - `ResendInvitationById(…)` → `Invitation.ResendById(…)`
  - `RevokeInvitation(invitation)` → `invitation.Revoke()`
  - `RevokeInvitationById(…)` → `Invitation.RevokeById(…)`
- No longer public, so a project cannot call them: `AlreadyHolds(…)`, `GrantWhatWasSent(…)`, `InvitationLink(…)`, `InviterName(…)`, `JoinWithLink(…)`, `MailAddressConfirmation(…)`, `MailInvitation(…)`, `MayMailAnInvitation(…)`, `NewInvitedAccount(…)`, `ProvesAddress(…)`, `TokenOf(…)`, `ViewOf(…)`, the components `AddressConfirmationMail` and `InvitationMail` (the default `InvitationMails` draw them; a mail of your own overrides `InvitationMails`), `InvitationAnswer`, `InvitationScreen` and `ProvenAddressAnswer` (the pages `InvitationPage` and `InvitationAsPage` draw them), and `InvitationRun.Principal`. They are the package's own now.
- Removed: `WaitingInvitations(…)`, which nothing called (`InvitationList` reads the waiting invitations itself).
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Invitations@3;`, then the calls above.
