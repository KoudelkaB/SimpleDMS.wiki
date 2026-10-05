# SimpleDMS Privacy Policy / Zásady ochrany soukromí

Effective date: 5 October 2026

SimpleDMS is an open-source desktop application published by Bohdan Koudelka through https://github.com/KoudelkaB/SimpleDMS. Contact: koudelkab@gmail.com.

## Data access and purpose

SimpleDMS reads and edits the XLSX register and documents in the local archive folder selected by the user. Cloud transfer is performed by the user’s separately configured synchronization client (Google Drive for desktop, Insync or rclone), under that client’s policies.

Connecting Google is optional. SimpleDMS requests openid, email and https://www.googleapis.com/auth/drive.metadata.readonly. It uses the account identifier and email to identify the connected account and reads file/folder names, IDs, MIME types and parent relationships to link archive records to Google Drive items, fill column Q and create document links/QR codes. It does not download document contents or modify Drive files through the Google API.

Google permission can cover metadata of all files accessible to the account. SimpleDMS limits its requests to the selected archive and document tree in its code. This restriction is not a folder-limited permission enforced by Google.

## Storage and sharing

Registers, documents, backups, settings, account identifiers/email, file IDs, links and print queues remain on the user’s computer or selected archive folder. Archive files may contain personal information entered by users. Sharing and synchronization are controlled by the user and their storage/synchronization provider.

SimpleDMS communicates directly with Google for sign-in and requested metadata. Access tokens are held in memory; refresh tokens are stored locally with Windows DPAPI or the Linux Secret Service keyring. The publisher does not operate a server receiving archive data, Google metadata or user tokens. SimpleDMS does not send analytics or telemetry to the publisher, sell Google user data, use it for advertising or use it to train AI models. Data is used only for the described features.

SimpleDMS’s use and transfer of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

## Retention and user controls

Google access requires user consent. Revoke SimpleDMS access at https://myaccount.google.com/connections. Revocation stops further authorized Google API access but does not delete local archives or backups.

Local data remains until the user removes it. To remove application settings, close SimpleDMS and remove its SimpleDMS directory under the operating system’s local application-data directory. On Linux, also remove the SimpleDMS Google entry from the Secret Service keyring. Archive folders and backups are separate: delete only copies you own and are permitted to remove. Uninstalling the app or revoking access does not automatically delete the shared archive.

The Google account and organizational administrator continue to control access to shared archives. OAuth authorization does not grant access to an archive the account cannot access.

## Changes and contact

Material changes to data access or use will be documented here and, when required, request new consent. Contact koudelkab@gmail.com or use the repository’s issue tracker. Do not post credentials, private documents or personal data in public GitHub issues.

## České shrnutí

SimpleDMS pracuje s místním archivem, který vyberete. Synchronizaci zajišťuje váš samostatný klient. Volitelné Google přihlášení umožňuje pouze číst názvy a ID pro doplnění Q a odkazů; přes Google API nečte obsah dokumentů ani nezapisuje na Drive. Oprávnění Googlu je širší než vybraný archiv, omezení na archiv vynucuje aplikace. Data ani tokeny nejsou odesílány vydavateli; aplikace nemá jeho server ani telemetrii. Přístup lze odvolat v Google účtu; místní archiv, zálohy a nastavení tím nejsou automaticky smazány.
