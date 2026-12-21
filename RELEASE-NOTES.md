SteamHub 0.1.10 adds a sharper full-app background, Steam restart control and taskbar icon repair.

The bubble artwork was upscaled 4x to 3228 x 868 and now continues behind the sidebar and every page. It stays fixed and preserves its proportions when the window changes size.

After adding a game, use Restart Steam to load the new library entry. SteamHub checks for running games, requests a normal Steam shutdown, waits for exit and starts Steam again. It never force-closes Steam or games.

Windows now receives both the small window icon and the large taskbar icon explicitly at startup.

Maintainers can publish future builds with scripts/Release-SteamHub.ps1, including signing, all installer/ZIP packaging, draft uploads, hash verification and publication. The user-facing PowerShell installer command remains unchanged.
