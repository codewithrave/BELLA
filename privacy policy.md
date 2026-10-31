# Bella Privacy Policy

Last updated: October 31, 2026

This policy describes how Bella handles information when you use its Discord bot and associated web music player. The information processed depends on the features you use and the services enabled by the operator of your Bella instance.

## Information Bella processes

- **Discord information:** User, server, channel, role, and message identifiers; usernames and display information; permissions; and voice-channel state needed to respond to commands and manage playback.
- **Commands and settings:** Command inputs, music searches, requested tracks, playlists, favorites, server configuration, customization settings, and feature access records, such as premium or blacklist status.
- **AFK information:** Your user ID, server ID for server-specific statuses, AFK reason, and the time the status was created. AFK reasons and timestamps can be displayed to other users through status commands, server AFK lists, and mention notifications. Global AFK statuses can appear across servers where Bella operates.
- **Spotify connections:** If you authorize Spotify access, Bella stores your linked Discord and Spotify identifiers, Spotify display name and profile URL, authorization scopes, access and refresh tokens, and token expiry and connection timestamps. Authorized features can read your profile and private or collaborative playlists within the permissions you grant.
- **Web player information:** If you use optional email sign-in, Bella stores your email address, account display name, sign-in link records, and session records. Personal library features can store favorites, listening history, and preferences.
- **Support and operational information:** Bug reports, information you submit to support, and runtime or error logs. Reports and logs can include user and server identifiers, command details, and diagnostic context. Hosting infrastructure may also process connection information, such as IP addresses, when handling requests.

Bella processes messages it can access to handle commands, mentions, and AFK behavior. Avoid including passwords, payment information, or other sensitive information in commands, AFK reasons, or bug reports.

## How information is used

Bella uses this information to provide music playback, save settings and libraries, display AFK statuses, authenticate users, maintain optional integrations, respond to support requests, diagnose errors, and prevent misuse.

## Storage and browser cookies

The bot and web player use SQLite databases and temporary caches. Spotify authorization tokens are stored so that an authorized connection can continue working and refresh when needed.

The web player uses a session cookie named `bella_email_session` for optional email sign-in. Signing out revokes the current session and clears its cookie. Blocking or clearing cookies can prevent signed-in features from working.

## When information is shared

Information is sent to services needed for the features you use:

- Discord receives bot interactions and messages. Information displayed in a server is visible according to that server's channel permissions.
- Spotify receives authorized API requests when you use Spotify features.
- Configured Lavalink nodes and music providers receive track searches, media references, and playback requests needed to deliver music.
- Hosting and infrastructure providers process information needed to operate the service.
- Bot operators and authorized support personnel may receive diagnostic logs and submitted bug reports, including through configured Discord channels or webhooks.

External services handle information under their own policies. A self-hosted instance may use different infrastructure or service providers.

## Retention

Saved settings, libraries, AFK records, and linked-account records can remain in the instance's databases until cleared through an available feature or removed by its operator. Sign-in links and sessions have expiry times; expiry does not necessarily erase the underlying database record. Retention of logs and backups depends on the instance's deployment and operator settings.

Removing the bot from a server, signing out, or revoking an external authorization does not by itself guarantee deletion of previously stored information.

## Your choices and deletion requests

- Use `/unafk` to clear your AFK status. Its scope option supports clearing server, global, or all of your AFK statuses.
- Use available library and settings controls to remove saved items or change preferences.
- Sign out of the web player to end your current session.
- Revoke Bella's Spotify access through your Spotify account controls to stop future authorized access. Contact the operator to request removal of the locally stored connection data.
- Ask the operator for access to, correction of, or deletion of information associated with your account or server. Include the relevant Discord user or server ID, or the email address used for web sign-in, so the operator can locate the records and verify the request. Never send passwords or authorization tokens.

For the main Bella instance, contact the team through the [Bella support server](https://discord.gg/bellamusic). For a separately hosted instance, contact its operator, who controls that instance's databases and logs.

## Security

Database, log, and token security depends on the instance's hosting configuration and access controls. No storage or transmission method can guarantee complete security.

## Changes to this policy

This policy may be updated as Bella's features or data handling change. The date above identifies the latest revision.
