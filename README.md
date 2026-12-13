# Kaldrix 3D Construction & Cost Estimation: MCP plugins for AI assistants

## Spis treści · Contents

| [Polski](#pluginy-kaldrix-dla-asystentów-ai) | [English](#where-to-find-things-in-kaldrix) |
| --- | --- |
| **[▶ Filmy krok po kroku](#filmy-krok-po-kroku)**<br>[Kaldrix](#film-kaldrix) · [ChatGPT](#film-chatgpt) · [Claude](#film-claude) · [Uprawnienia](#film-permissions) · [Gemini do plików](#film-gemini) | **[▶ Setup videos](#setup-videos)**<br>[Kaldrix](#video-kaldrix) · [ChatGPT](#video-chatgpt) · [Claude](#video-claude) · [Permissions](#video-permissions) · [Gemini for files](#video-gemini) |
| [Gdzie co znaleźć](#gdzie-co-znaleźć-w-kaldrix) · [Włącz MCP dla firmy](#ustaw-firmę-w-kaldrix) | [Find the right tab](#where-to-find-things-in-kaldrix) · [Enable MCP](#set-up-your-company-in-kaldrix) |
| [Serwer czy wtyczka?](#kiedy-wystarczy-samo-połączenie) · [Pobieranie i instalacja](#wybierz-narzędzie-ai) · [Aktualizacje](#jak-zaktualizować-połączenie) | [Server or plugin?](#when-is-a-connection-enough) · [Downloads and setup](#choose-your-ai-tool) · [Updates](#how-to-update) |
| [Logowanie i dostęp](#zaloguj-się-do-właściwej-firmy) · [Przykłady](#wypróbuj-na-swoich-projektach) · [Dane i prywatność](#dokąd-trafiają-dane) | [Sign-in and access](#sign-in-to-the-right-company) · [Examples](#try-it-on-your-own-projects) · [Data and privacy](#where-your-data-goes) |

## Where to find things in Kaldrix

[Read the MCP guide on kaldrix.pl](https://kaldrix.pl/help/mcp-connection) · [Open MCP settings](https://app.kaldrix.pl/settings/mcp) · [Watch the videos](#setup-videos)

**First connection?** [Enable MCP for your company](#set-up-your-company-in-kaldrix), then choose [ChatGPT](#video-chatgpt), [Claude](#video-claude) or [another tool](#choose-your-ai-tool). For a first test, [allow read access only](https://kaldrix.pl/help/mcp-connection#scenario-2-connect-the-agent-with-read-access-only).

Sign in to [app.kaldrix.pl](https://app.kaldrix.pl/), select your company and go to **Settings → Company → MCP server**. Each link below opens the corresponding tab.

| Tab | What you can do |
| --- | --- |
| [Connection](https://app.kaldrix.pl/settings/mcp) | Enable MCP, copy the server address or choose your AI tool. |
| [MCP clients](https://app.kaldrix.pl/settings/mcp?tab=clients) | See connected tools. Expand **Manage my connections** to disconnect one. |
| [Live](https://app.kaldrix.pl/settings/mcp?tab=live) | Follow operations as your assistant works. |
| [History](https://app.kaldrix.pl/settings/mcp?tab=history) | Check what the assistant did, when it ran and whether it succeeded. |
| [Usage](https://app.kaldrix.pl/settings/mcp?tab=usage) | Check your daily limit. This tab requires access to both billing and usage. |

[Download a plugin](https://kaldrix.pl/integrations.html#mcp-plugins) · [Update a plugin](#how-to-update) · [Troubleshoot a connection](https://kaldrix.pl/help/mcp-connection#if-the-connection-does-not-work)

**Server address** — copy it when your app asks for it.

```text
https://api.kaldrix.pl/mcp
```

## Setup videos

Follow the steps in order. Press ▶ to play a video with Polish captions. You can watch without a GitHub account. Use **Download** below the player to save the WebM file.

[1. Kaldrix](#video-kaldrix) · [2A. ChatGPT](#video-chatgpt) · [2B. Claude](#video-claude) · [3. Permissions](#video-permissions) · [↑ Contents](#spis-treści--contents)

**Choose either 2A or 2B.** Until the plugins appear in the official directories, use the ZIP links below or the **Download ZIP and open…** button in Kaldrix. The button downloads the ZIP from GitHub and opens the plugin page in a new tab. Upload the entire file from Downloads without unpacking it. If uploads are unavailable on your account, check the [connection options](#choose-your-ai-tool).

<a name="video-kaldrix"></a>

### 1. Start in Kaldrix

Open [MCP server](https://app.kaldrix.pl/settings/mcp) under **Settings → Company**. In **Connection**, check company access. If disabled, ask someone with full access to company settings to enable it. Under **How to connect**, choose ChatGPT or Claude.

[1. Start in Kaldrix](https://github.com/user-attachments/assets/f67b31f9-837f-4c01-9f2f-56282e55615e)

[Download (WebM, 38 s)](https://github.com/soft-yoo/kaldrix-mcp-plugins/raw/7ee76f93fc31b7f6856ee53a41ae6f10c6c58cde/guides/kaldrix-pl.webm) · [↑ Contents](#spis-treści--contents)

<a name="video-chatgpt"></a>

### 2A. Add to ChatGPT

Download [kaldrix-chatgpt.zip](https://github.com/soft-yoo/kaldrix-mcp-plugins/releases/latest/download/kaldrix-chatgpt.zip). Open [ChatGPT plugins](https://chatgpt.com/plugins), choose **Add → Add ZIP file**, select the ZIP and click **Add plugin**. If prompted, enter `https://api.kaldrix.pl/mcp`.

[2A. Add to ChatGPT](https://github.com/user-attachments/assets/98066ad9-8eca-476c-a8b1-2fbb6f0998bf)

[Download (WebM, 28 s)](https://github.com/soft-yoo/kaldrix-mcp-plugins/raw/7ee76f93fc31b7f6856ee53a41ae6f10c6c58cde/guides/chatgpt-pl.webm) · [↑ Contents](#spis-treści--contents)

<a name="video-claude"></a>

### 2B. Add to Claude

Download [kaldrix-claude.zip](https://github.com/soft-yoo/kaldrix-mcp-plugins/releases/latest/download/kaldrix-claude.zip). Open [Claude plugins](https://claude.ai/plugins), select **Add → Upload plugin → browse**, choose the ZIP and check the preview. Click **Upload**. Connect Kaldrix under **Connectors**.

[2B. Add to Claude](https://github.com/user-attachments/assets/bf5e45f3-d4bc-4e3d-b857-90e3c395403d)

[Download (WebM, 30 s)](https://github.com/soft-yoo/kaldrix-mcp-plugins/raw/7ee76f93fc31b7f6856ee53a41ae6f10c6c58cde/guides/claude-pl.webm) · [↑ Contents](#spis-treści--contents)

<a name="video-permissions"></a>

### 3. Connect your account

Start the connection in your AI app. Sign in if asked. With an active Kaldrix session you may go straight to the consent screen, as shown in ChatGPT. Check the company, [choose permissions](#sign-in-to-the-right-company) and select **Allow access** only if you agree. The video stops before approval.

[3. Connect your account](https://github.com/user-attachments/assets/2da8ede9-1129-4c76-a087-49f9cc454a1a)

[Download (WebM, 40 s)](https://github.com/soft-yoo/kaldrix-mcp-plugins/raw/7ee76f93fc31b7f6856ee53a41ae6f10c6c58cde/guides/login-pl.webm) · [↑ Contents](#spis-treści--contents)

**Check the connection.** Replace Oak House with your project name.

> How much does the roof cost in the Oak House estimate? Tell me which estimate you used. Don’t change anything.

If the assistant can’t find the estimate, check the project name, [selected company and access to prices](#sign-in-to-the-right-company).

<a name="video-gemini"></a>

### Gemini in a browser · Review exported files

[Add the skill in Gemini](https://github.com/user-attachments/assets/0b817fb9-745b-40c7-ad7d-2ba5e94c99be)

[Download](https://github.com/soft-yoo/kaldrix-mcp-plugins/raw/7ee76f93fc31b7f6856ee53a41ae6f10c6c58cde/guides/gemini-pl.webm) · [↑ Contents](#spis-treści--contents)

Download [kaldrix-gemini-skill.zip](https://github.com/soft-yoo/kaldrix-mcp-plugins/raw/7ee76f93fc31b7f6856ee53a41ae6f10c6c58cde/guides/kaldrix-gemini-skill.zip). If your account has [Gemini Skills](https://gemini.google.com/customize/skills), select **Create → Upload → Files**, choose the ZIP, [review the instructions](https://github.com/soft-yoo/kaldrix-mcp-plugins/blob/7ee76f93fc31b7f6856ee53a41ae6f10c6c58cde/guides/SKILL.md) and click **Create**. Attach an exported estimate, offer or schedule. This skill works with the content you provide and has no MCP connection to your company. For live project data in a terminal, see [Gemini CLI](#gemini-cli).

<a name="quick-start"></a>

## When is a connection enough?

- **MCP server · Start here.** Ask about a figure or a date. Your assistant can read the project details you give it access to.
- **Plugin · Optional.** Install it later for work that takes several steps. Try “Break down the roof cost into materials and labour. Flag missing prices.” The plugin gives the assistant instructions for checking the estimate. It grants no extra access.
- **Kaldrix agents · In testing.** In the future you’ll be able to ask for a roofing quote directly in Kaldrix. For now, ask in your connected AI app.

[Choose a download](#choose-your-ai-tool) · [More examples](#try-it-on-your-own-projects) · [Updates](#how-to-update)

<a name="what-the-terms-mean"></a>

<details>
<summary>What the terms mean</summary>

**MCP** is how your AI app communicates with Kaldrix. The **connector** saves the connection in that app. Each **tool** handles one action, such as listing the estimates for a project.

A **skill** is a set of instructions for a task. The plugin includes the connection settings and five skills for reviewing projects, checking estimates, pricing services, managing construction work and modelling buildings. In Gemini CLI you install these as an **extension**.

</details>

<a name="before-you-start"></a>

<a name="enable-ai-connections-in-kaldrix-first"></a>

## Set up your company in Kaldrix

1. Sign in to [Kaldrix](https://app.kaldrix.pl/) and select the company you want to connect. Check that the **AI** feature is on in **Subscription → Features**. If it is off, ask the company owner to check the plan and enable it.
2. Open [**Tools → MCP server**](https://app.kaldrix.pl/settings/mcp) or **Company settings → MCP server**. Select **Connection**. If connections are off, ask someone with full access to **Company details and settings** to enable them and confirm the change for the company.
3. Choose ChatGPT or Claude to see connection instructions and available plugins. For other tools, see the [list below](#choose-your-ai-tool). If it asks for a server URL, use **Copy address** in Kaldrix. The public Kaldrix address is `https://api.kaldrix.pl/mcp`.

**Older versions of Kaldrix** used **Agents → Add an agent → Connectors**.

<a name="download-and-install"></a>

## Choose your AI tool

We’re working on getting Kaldrix listed in official AI app directories. You can connect now using the steps below.

ChatGPT and Claude can connect by address. For the optional plugin, follow the [setup videos](#setup-videos). If you run an install command, it downloads the package for you.

For a manual download, use a link in the table. The green **Code → Download ZIP** button gives you the whole repository. None of the packages contain your company data.

| AI tool | How to connect | Package |
| --- | --- | --- |
| ChatGPT in a browser | [Add a custom MCP server](#chatgpt-web) | Optional on the web [kaldrix-chatgpt.zip](https://github.com/soft-yoo/kaldrix-mcp-plugins/releases/latest/download/kaldrix-chatgpt.zip) |
| Codex | [Install from the terminal](#codex) | Kaldrix plugin and MCP connection |
| Claude Code | [Install the plugin](#claude-code) | [kaldrix-claude.zip](https://github.com/soft-yoo/kaldrix-mcp-plugins/releases/latest/download/kaldrix-claude.zip) |
| Claude, Claude Desktop and Cowork | [Add a custom connector](#claude-claude-desktop-and-cowork) | Optional on the web [kaldrix-claude.zip](https://github.com/soft-yoo/kaldrix-mcp-plugins/releases/latest/download/kaldrix-claude.zip) |
| Gemini CLI | [Install the extension](#gemini-cli) | [kaldrix-gemini.zip](https://github.com/soft-yoo/kaldrix-mcp-plugins/releases/latest/download/kaldrix-gemini.zip) |
| Another MCP client | [Connect by address](#manual-mcp-connection) | Connect by address |

See the [latest release](https://github.com/soft-yoo/kaldrix-mcp-plugins/releases/latest) for the MCP packages and the `SHA256SUMS` file. To verify downloaded ZIP files, place them next to that file and run `sha256sum -c SHA256SUMS --ignore-missing`.

<a name="chatgpt-and-codex"></a>

### ChatGPT (web)

OpenAI documents full custom MCP support on ChatGPT web for Business, Enterprise and Edu workspaces. In Business, an admin or owner creates the connection. In Enterprise or Edu, a workspace admin can also give selected members permission to create it. If Kaldrix has already been made available in your workspace, find it under **Plugins** and connect with your own Kaldrix account.

1. Open **Plugins**, select **+** and choose **Add custom MCP server**.
2. Name it `Kaldrix`, paste the HTTPS address from Kaldrix and choose **OAuth** for sign-in. Review the warning, then select **Create as a plugin**.
3. Install and connect the plugin. When Kaldrix opens in your browser, [sign in and select the company](#sign-in-to-the-right-company). In a new conversation, type `@` and choose the Kaldrix plugin.

If the option to add a server is missing, check your workspace permissions. Workspaces with the older interface can follow OpenAI’s **Legacy custom app configuration** instructions. [OpenAI Help Center](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt)

### Codex

Install [Codex CLI](https://developers.openai.com/codex/cli/) and run `codex login` to sign in. To get the Kaldrix instructions, run these commands in your terminal, one at a time. You don’t need to download a ZIP.

```sh
codex plugin marketplace add soft-yoo/kaldrix-mcp-plugins
codex plugin add kaldrixprod@kaldrix
codex plugin list
```

If the name `kaldrix` is already in use, run `codex plugin marketplace list --json`. Continue only if the source is `https://github.com/soft-yoo/kaldrix-mcp-plugins.git`. If this marketplace is missing the plugin, [refresh it](#how-to-update).

**Connect your company.** Run `codex mcp list`. If Kaldrix is missing, add the server with the first command. If you haven’t approved access yet, run the second. In your browser, select the same Kaldrix account and company you use in the app.

```sh
codex mcp add kaldrix --url https://api.kaldrix.pl/mcp
codex mcp login kaldrix
```

Open a new Codex session and enter `/mcp` to check the connection. If you use the desktop app on the same Codex host, you can set it up under **Settings → MCP servers → Add server** with **Streamable HTTP**, then save, restart and choose **Authenticate** if prompted. [Codex MCP documentation](https://developers.openai.com/codex/mcp)

<a name="claude"></a>

<a name="claude-code-terminal"></a>

### Claude Code

With Claude Code installed, run both commands in a terminal:

```sh
claude plugin marketplace add soft-yoo/kaldrix-mcp-plugins
claude plugin install kaldrixprod@kaldrix
```

Open a new Claude Code session, enter `/mcp` and choose the Kaldrix server to sign in. To connect by address instead of installing the plugin, run `claude mcp add --transport http kaldrix https://api.kaldrix.pl/mcp` and use the same `/mcp` sign-in. [Claude Code plugin guide](https://code.claude.com/docs/en/plugins/install) · [Claude Code MCP guide](https://code.claude.com/docs/en/mcp)

<a name="claudeai-claude-desktop-and-cowork"></a>

### Claude, Claude Desktop and Cowork

On an individual account, open **Customize → Connectors**, select **+ Add → Add custom connector** and paste the address from Kaldrix. Continue with **OAuth** and select automatic registration (DCR) if Claude asks how to register the client. Add the connector and use **Connect** to sign in.

On Team and Enterprise plans, ask someone with the required Claude permissions to add the connector in **Organization settings → Connectors**. Then find Kaldrix under **Customize → Connectors** and select **Connect** on your own account. [Claude Help Center](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)

### Gemini CLI

With Gemini CLI installed, run this command in a terminal and confirm the installation:

```sh
gemini extensions install https://github.com/soft-yoo/kaldrix-mcp-plugins
```

Open Gemini CLI, enter `/mcp auth kaldrix` and sign in to Kaldrix. Gemini CLI selects the release package for your operating system. [Gemini CLI extensions](https://geminicli.com/docs/extensions/) · [Gemini CLI MCP sign-in](https://geminicli.com/docs/tools/mcp-server/)

### Manual MCP connection

If your client supports remote MCP and OAuth, add a server named `Kaldrix` with the address `https://api.kaldrix.pl/mcp` (or use **Copy address** in Kaldrix). Choose **Streamable HTTP** and **OAuth** if your client asks for them. If it asks how to register the OAuth client, choose automatic registration (DCR). Start sign-in in your AI tool.

## How to update

If your assistant is missing a new feature, check how you connected. Installing a package once may leave you on an older version.

| How you connected | What to do |
| --- | --- |
| [Codex CLI plugin](#codex) | Run `codex plugin marketplace upgrade kaldrix`, then `codex plugin add kaldrixprod@kaldrix`. Check the version with `codex plugin list` and open a new session. |
| By server address | No ZIP to replace. Refresh the tools in your AI app if needed. In a shared ChatGPT workspace, [ask an admin to review and publish tool changes](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt). |
| [Claude Code plugin](https://code.claude.com/docs/en/discover-plugins) | If automatic updates are off, run `claude plugin marketplace update kaldrix`, then `claude plugin update kaldrixprod@kaldrix`. Start a new session. |
| [Gemini CLI extension](https://geminicli.com/docs/extensions/reference/) | Run `gemini extensions update kaldrixprod` and restart Gemini CLI. |
| Manually installed ZIP | Compare the installed version with the [latest release](https://github.com/soft-yoo/kaldrix-mcp-plugins/releases/latest). If newer, download the file for your tool and repeat its installation steps. |

## Sign in to the right company

1. If asked, sign in on the Kaldrix page opened by your AI tool using your own account. If you use a password, first use **My Profile → Security → Turn on the phone code** in Kaldrix to set up an authenticator app on your phone. Google sign-in skips the extra Kaldrix code.
2. On the consent screen, check the selected company and the requested access. To try the examples with read-only access, select **Read** in the areas you want to use and clear **Create and edit** and **Delete** wherever they are selected. Confirm with **Allow access** and return to your AI tool.
3. Open [**MCP server → MCP clients**](https://app.kaldrix.pl/settings/mcp?tab=clients) and expand **Manage my connections**. If you chose the wrong company, select **Disconnect** next to the tool, confirm and reconnect to the right company.

[Return to the list of MCP tabs](#where-to-find-things-in-kaldrix).

The assistant works within the access you grant and the permissions you currently have in the selected company. Available tools also depend on enabled features and usage limits. Changes to company data require an active plan or trial. Turning off AI connections for the company blocks its connected assistants.

<a name="try-asking"></a>

<a name="what-you-can-do"></a>

## Try it on your own projects

Replace `Oak House` with a project you can access. Pick the Kaldrix plugin or connector in your AI tool if the tool asks which connection to use.

| Ask your assistant | What you get |
| --- | --- |
| “Find projects in Kaldrix with Oak in their name. Show their names and project types.” | A shortlist of matching projects you can open in Kaldrix. |
| “Find the current estimate for Oak House. Show net, VAT and gross totals. Check for warnings and tell me if any checks were unavailable.” | Amounts to review before you send an offer. Checking warnings may also require access to prices. |
| “Show the work plan for Oak House. List the next stages, their dates and any delays shown in the schedule.” | A quick view of upcoming work when the project has a schedule and you can read it. |
| “Using the Oak House estimate, draft a short offer email here in the chat. I will review it. Do not send it, save it in Kaldrix or create a share link.” | Text you can review and copy yourself. This example only needs read access. |

## Where your data goes

Kaldrix reads and saves company data through its MCP server. Your AI provider can process the data returned for your request under its own policies. When you ask to upload a large file, Kaldrix provides a one-time address for its file storage. The packages include no passwords or access tokens.

[Help](https://kaldrix.pl/integrations.html) · [Privacy](https://kaldrix.pl/app-privacy.html) · [Terms](https://kaldrix.pl/app-terms.html)

---

# Pluginy Kaldrix dla asystentów AI

[↑ Spis treści](#spis-treści--contents) · [Filmy krok po kroku](#filmy-krok-po-kroku) · [English](#where-to-find-things-in-kaldrix)

## Gdzie co znaleźć w Kaldrix?

[Dokumentacja MCP na kaldrix.pl](https://kaldrix.pl/pomoc/mcp-connection) · [Otwórz ustawienia MCP](https://app.kaldrix.pl/settings/mcp) · [Obejrzyj filmy](#filmy-krok-po-kroku)

**Pierwsze połączenie?** [Włącz MCP dla firmy](#ustaw-firmę-w-kaldrix), a potem wybierz [ChatGPT](#film-chatgpt), [Claude](#film-claude) lub [inne narzędzie](#wybierz-narzędzie-ai). Na próbę [zezwól tylko na odczyt](https://kaldrix.pl/pomoc/mcp-connection#scenariusz-2-połacz-agenta-i-wybierz-tylko-odczyt).

Zaloguj się do [app.kaldrix.pl](https://app.kaldrix.pl/), wybierz firmę i przejdź do **Ustawienia → Firma → Serwer MCP**. Kliknij nazwę zakładki w tabeli, żeby otworzyć ją w aplikacji.

| Zakładka | Co tu zrobisz |
| --- | --- |
| [Połączenie](https://app.kaldrix.pl/settings/mcp) | Włączysz MCP, skopiujesz adres serwera i wybierzesz narzędzie AI. |
| [Klienci MCP](https://app.kaldrix.pl/settings/mcp?tab=clients) | Sprawdzisz podłączone narzędzia. Aby odłączyć jedno z nich, rozwiń **Zarządzaj moimi połączeniami**. |
| [Na żywo](https://app.kaldrix.pl/settings/mcp?tab=live) | Zobaczysz, co asystent robi w tej chwili. |
| [Historia](https://app.kaldrix.pl/settings/mcp?tab=history) | Sprawdzisz, co zrobił asystent, kiedy i z jakim wynikiem. |
| [Użycie](https://app.kaldrix.pl/settings/mcp?tab=usage) | Sprawdzisz dzienny limit. Ta zakładka wymaga dostępu do rozliczeń i użycia. |

[Pobierz wtyczkę](https://kaldrix.pl/integracje.html#mcp-plugins) · [Zaktualizuj wtyczkę](#jak-zaktualizować-połączenie) · [Rozwiąż problem z połączeniem](https://kaldrix.pl/pomoc/mcp-connection#gdy-połaczenie-nie-działa)

**Adres serwera** — skopiuj go, gdy program o niego poprosi.

```text
https://api.kaldrix.pl/mcp
```

## Filmy krok po kroku

Wybierz ▶, żeby obejrzeć film z polskimi napisami. Nie musisz logować się do GitHuba. Jeśli chcesz zapisać plik WebM, wybierz **Pobierz film**.

[1. Kaldrix](#film-kaldrix) · [2A. ChatGPT](#film-chatgpt) · [2B. Claude](#film-claude) · [3. Uprawnienia](#film-permissions) · [↑ Spis treści](#spis-treści--contents)

**Wybierz krok 2A albo 2B.** Do czasu publikacji w katalogach skorzystaj z linków poniżej lub przycisku w Kaldrix. Przycisk **Pobierz ZIP i otwórz…** rozpocznie pobieranie z GitHuba i otworzy wtyczki w nowej karcie. Wgraj tam cały ZIP z folderu Pobrane bez rozpakowywania. Jeśli na Twoim koncie brakuje tej opcji, sprawdź [inne sposoby połączenia](#wybierz-narzędzie-ai).

<a name="film-kaldrix"></a>

### 1. Zacznij w Kaldrix

Wybierz **Ustawienia → Firma → [Serwer MCP](https://app.kaldrix.pl/settings/mcp) → Połączenie**. Sprawdź dostęp dla firmy. Jeśli jest wyłączony, osoba z pełnym dostępem do ustawień firmy klika **Włącz serwer MCP** i potwierdza zmianę. W sekcji **Jak się połączyć** wybierz ChatGPT lub Claude.

[1. Zacznij w Kaldrix](https://github.com/user-attachments/assets/f67b31f9-837f-4c01-9f2f-56282e55615e)

[Pobierz film (WebM, 38 s)](https://github.com/soft-yoo/kaldrix-mcp-plugins/raw/7ee76f93fc31b7f6856ee53a41ae6f10c6c58cde/guides/kaldrix-pl.webm) · [↑ Spis treści](#spis-treści--contents)

<a name="film-chatgpt"></a>

### 2A. Dodaj do ChatGPT

Pobierz [kaldrix-chatgpt.zip](https://github.com/soft-yoo/kaldrix-mcp-plugins/releases/latest/download/kaldrix-chatgpt.zip). We [wtyczkach ChatGPT](https://chatgpt.com/plugins) wybierz **Dodaj → Prześlij archiwum wtyczki** (Add ZIP file). Wskaż ZIP i kliknij **Dodaj wtyczkę**. Jeśli ChatGPT zapyta o adres, wpisz `https://api.kaldrix.pl/mcp`.

[2A. Dodaj do ChatGPT](https://github.com/user-attachments/assets/98066ad9-8eca-476c-a8b1-2fbb6f0998bf)

[Pobierz film (WebM, 28 s)](https://github.com/soft-yoo/kaldrix-mcp-plugins/raw/7ee76f93fc31b7f6856ee53a41ae6f10c6c58cde/guides/chatgpt-pl.webm) · [↑ Spis treści](#spis-treści--contents)

<a name="film-claude"></a>

### 2B. Dodaj do Claude

Pobierz [kaldrix-claude.zip](https://github.com/soft-yoo/kaldrix-mcp-plugins/releases/latest/download/kaldrix-claude.zip). We [wtyczkach Claude](https://claude.ai/plugins) wybierz **Add → Upload plugin → browse**. Wskaż ZIP, sprawdź podgląd i kliknij **Upload**. W sekcji **Connectors** połącz Kaldrix.

[2B. Dodaj do Claude](https://github.com/user-attachments/assets/bf5e45f3-d4bc-4e3d-b857-90e3c395403d)

[Pobierz film (WebM, 30 s)](https://github.com/soft-yoo/kaldrix-mcp-plugins/raw/7ee76f93fc31b7f6856ee53a41ae6f10c6c58cde/guides/claude-pl.webm) · [↑ Spis treści](#spis-treści--contents)

<a name="film-permissions"></a>

### 3. Połącz konto

Rozpocznij połączenie w narzędziu AI. Zaloguj się, jeśli Kaldrix o to poprosi. Przy aktywnej sesji od razu zobaczysz ekran zgody, tak jak na filmie z ChatGPT. Sprawdź firmę i [wybierz uprawnienia](#zaloguj-się-do-właściwej-firmy). Jeśli się zgadzasz, kliknij **Zezwól na dostęp**. Nagranie kończy się przed zatwierdzeniem.

[3. Połącz konto](https://github.com/user-attachments/assets/2da8ede9-1129-4c76-a087-49f9cc454a1a)

[Pobierz film (WebM, 40 s)](https://github.com/soft-yoo/kaldrix-mcp-plugins/raw/7ee76f93fc31b7f6856ee53a41ae6f10c6c58cde/guides/login-pl.webm) · [↑ Spis treści](#spis-treści--contents)

**Sprawdź połączenie.** Zamiast „Dom przy Dębowej” wpisz nazwę swojego projektu.

> Ile kosztuje dach w projekcie Dom przy Dębowej? Podaj też nazwę kosztorysu, z którego bierzesz kwotę. Niczego nie zmieniaj.

Jeśli asystent nie widzi kosztorysu, sprawdź nazwę projektu, [wybraną firmę i dostęp do cen](#zaloguj-się-do-właściwej-firmy).

<a name="film-gemini"></a>

### Gemini w przeglądarce · Sprawdzanie plików

[Dodaj umiejętność w Gemini](https://github.com/user-attachments/assets/0b817fb9-745b-40c7-ad7d-2ba5e94c99be)

[Pobierz film](https://github.com/soft-yoo/kaldrix-mcp-plugins/raw/7ee76f93fc31b7f6856ee53a41ae6f10c6c58cde/guides/gemini-pl.webm) · [↑ Spis treści](#spis-treści--contents)

Pobierz [kaldrix-gemini-skill.zip](https://github.com/soft-yoo/kaldrix-mcp-plugins/raw/7ee76f93fc31b7f6856ee53a41ae6f10c6c58cde/guides/kaldrix-gemini-skill.zip). Jeśli masz dostęp do [umiejętności Gemini](https://gemini.google.com/customize/skills), wybierz **Utwórz → Prześlij → pliki**. Wskaż ZIP, [sprawdź instrukcje](https://github.com/soft-yoo/kaldrix-mcp-plugins/blob/7ee76f93fc31b7f6856ee53a41ae6f10c6c58cde/guides/SKILL.md) i kliknij **Utwórz**. Dołącz wyeksportowany kosztorys, ofertę lub harmonogram. Umiejętność działa na dostarczonych materiałach i nie łączy się z firmą przez MCP. Dostęp do bieżących danych z terminala opisuje [instrukcja Gemini CLI](#instalacja-w-gemini-cli).

## Kiedy wystarczy samo połączenie?

- **Serwer MCP · Na początek.** Zapytaj o kwotę lub termin. Asystent sprawdzi dane projektu, do których dajesz mu dostęp.
- **Wtyczka · Opcjonalnie.** Możesz ją doinstalować później. Przydaje się przy pracy w kilku krokach. Poproś „Rozpisz koszt dachu na materiały i robociznę. Wskaż pozycje bez ceny”. Wtyczka podpowiada asystentowi, jak sprawdzić kosztorys. Nie zwiększa jego uprawnień.
- **Agenci w Kaldrix · W testach.** W przyszłości zlecisz przygotowanie oferty na dach bezpośrednio w Kaldrix. Na razie wpisuj polecenia w połączonym programie AI.

[Co pobrać](#wybierz-narzędzie-ai) · [Więcej przykładów](#wypróbuj-na-swoich-projektach) · [Aktualizacje](#jak-zaktualizować-połączenie)

<a name="co-oznaczają-te-nazwy"></a>

<details>
<summary>Co oznaczają te nazwy?</summary>

**MCP** to sposób, w jaki program AI porozumiewa się z Kaldrix. **Konektor** to połączenie zapisane w tym programie. Każde **narzędzie** służy do jednej czynności, np. wyświetlenia kosztorysów projektu.

**Skill** to instrukcja wykonania zadania. **Wtyczka** (plugin) zawiera ustawienia połączenia i pięć takich instrukcji. Pomagają sprawdzić stan projektu, przejrzeć kosztorys, wycenić usługi, prowadzić budowę i tworzyć model budynku. W Gemini CLI instalujesz je jako **rozszerzenie**.

</details>

<a name="zanim-zaczniesz"></a>

<a name="najpierw-włącz-połączenia-ai-w-kaldrix"></a>

## Ustaw firmę w Kaldrix

1. Zaloguj się do [Kaldrix](https://app.kaldrix.pl/) i wybierz firmę, którą chcesz połączyć. Sprawdź w **Subskrypcja → Funkcje**, czy moduł **AI** jest włączony. Jeśli jest wyłączony, poproś właściciela firmy o sprawdzenie planu i włączenie modułu.
2. Wybierz [**Narzędzia → Serwer MCP**](https://app.kaldrix.pl/settings/mcp) lub **Ustawienia firmy → Serwer MCP**. Otwórz zakładkę **Połączenie**. Jeśli połączenia są wyłączone, poproś osobę z pełnym dostępem do **Danych i ustawień firmy** o ich włączenie i potwierdzenie zmiany dla całej firmy.
3. Wybierz ChatGPT lub Claude, aby zobaczyć instrukcje połączenia i dostępne wtyczki. Pozostałe narzędzia znajdziesz [na liście poniżej](#wybierz-narzędzie-ai). Jeśli poprosi o adres serwera, użyj przycisku **Kopiuj adres** w Kaldrix. Publiczny adres Kaldrix to `https://api.kaldrix.pl/mcp`.

**W starszych wersjach Kaldrix** wybierz **Agenci → Dodaj agenta → Konektory**.

<a name="pobieranie-i-instalacja"></a>

## Wybierz narzędzie AI

Pracujemy nad dodaniem Kaldrix do oficjalnych katalogów aplikacji AI. Już teraz możesz połączyć się według poniższych instrukcji.

ChatGPT i Claude możesz połączyć przez adres. Jeśli chcesz też wtyczkę, zobacz [filmy krok po kroku](#filmy-krok-po-kroku). Jeśli korzystasz z polecenia instalacji, program sam pobierze wtyczkę.

Jeśli pobierasz plik samodzielnie, użyj linku w tabeli. Zielony przycisk **Code → Download ZIP** pobiera cały kod projektu. Paczki nie zawierają danych Twojej firmy.

| Narzędzie AI | Jak podłączyć | Paczka |
| --- | --- | --- |
| ChatGPT w przeglądarce | [Dodaj własny serwer MCP](#chatgpt-w-przeglądarce) | W przeglądarce opcjonalnie [kaldrix-chatgpt.zip](https://github.com/soft-yoo/kaldrix-mcp-plugins/releases/latest/download/kaldrix-chatgpt.zip) |
| Codex | [Zainstaluj w terminalu](#połączenie-w-codex) | Wtyczka Kaldrix i połączenie z MCP |
| Claude Code | [Zainstaluj wtyczkę](#instalacja-w-claude-code) | [kaldrix-claude.zip](https://github.com/soft-yoo/kaldrix-mcp-plugins/releases/latest/download/kaldrix-claude.zip) |
| Claude, Claude Desktop i Cowork | [Dodaj własny konektor](#claude-claude-desktop-i-cowork) | W przeglądarce opcjonalnie [kaldrix-claude.zip](https://github.com/soft-yoo/kaldrix-mcp-plugins/releases/latest/download/kaldrix-claude.zip) |
| Gemini CLI | [Zainstaluj rozszerzenie](#instalacja-w-gemini-cli) | [kaldrix-gemini.zip](https://github.com/soft-yoo/kaldrix-mcp-plugins/releases/latest/download/kaldrix-gemini.zip) |
| Inne narzędzie MCP | [Połącz przez adres](#ręczne-połączenie-mcp) | Połączenie przez adres |

W [najnowszym wydaniu](https://github.com/soft-yoo/kaldrix-mcp-plugins/releases/latest) znajdziesz paczki MCP i listę sum kontrolnych `SHA256SUMS`. Aby sprawdzić pobrane paczki ZIP, umieść je obok tego pliku i wpisz `sha256sum -c SHA256SUMS --ignore-missing`.

<a name="instalacja-w-chatgpt-i-codex"></a>

### ChatGPT (w przeglądarce)

Według OpenAI pełna obsługa własnych serwerów MCP w przeglądarce jest dostępna w przestrzeniach ChatGPT Business, Enterprise i Edu. W Business połączenie dodaje administrator lub właściciel. W Enterprise i Edu administrator może też dać wybranym osobom dostęp do tej opcji. Jeśli Kaldrix jest już dostępny w Twojej przestrzeni, znajdź go w **Plugins** i połącz z własnym kontem Kaldrix.

1. Otwórz **Plugins**, wybierz **+**, a następnie **Add custom MCP server**.
2. Wpisz nazwę `Kaldrix`, wklej adres HTTPS z Kaldrix i wybierz logowanie przez **OAuth**. Przeczytaj ostrzeżenie i wybierz **Create as a plugin**.
3. Zainstaluj i połącz wtyczkę. Gdy w przeglądarce otworzy się Kaldrix, [zaloguj się i wybierz firmę](#zaloguj-się-do-właściwej-firmy). W nowej rozmowie wpisz `@` i wybierz wtyczkę Kaldrix.

Jeśli nie widzisz opcji dodania serwera, sprawdź swoje uprawnienia w przestrzeni ChatGPT. Dla starszego widoku OpenAI opisuje osobną ścieżkę w sekcji **Legacy custom app configuration**. [Pomoc OpenAI](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt)

<a name="codex-1"></a>

### Połączenie w Codex

Zainstaluj [Codex CLI](https://developers.openai.com/codex/cli/) i zaloguj się poleceniem `codex login`. Aby dodać instrukcje pracy z Kaldrix, uruchom w terminalu kolejno trzy polecenia. Nie musisz pobierać ZIP-a.

```sh
codex plugin marketplace add soft-yoo/kaldrix-mcp-plugins
codex plugin add kaldrixprod@kaldrix
codex plugin list
```

Jeśli nazwa `kaldrix` jest już zajęta, wpisz `codex plugin marketplace list --json`. Kontynuuj tylko wtedy, gdy źródłem jest `https://github.com/soft-yoo/kaldrix-mcp-plugins.git`. Jeśli nie widzisz wtyczki, [odśwież katalog](#jak-zaktualizować-połączenie).

**Połącz firmę.** Wpisz `codex mcp list`. Jeśli nie widzisz Kaldrix, dodaj serwer pierwszym poleceniem. Jeśli nadal brakuje zgody na dostęp, uruchom drugie. W przeglądarce wybierz to samo konto Kaldrix i tę samą firmę co w aplikacji.

```sh
codex mcp add kaldrix --url https://api.kaldrix.pl/mcp
codex mcp login kaldrix
```

Otwórz nową sesję Codex i wpisz `/mcp`, aby sprawdzić połączenie. Jeśli korzystasz z aplikacji komputerowej na tym samym komputerze, możesz dodać serwer w **Settings → MCP servers → Add server**. Wybierz **Streamable HTTP**, zapisz, uruchom aplikację ponownie i wybierz **Authenticate**, gdy pojawi się prośba o logowanie. [Instrukcja MCP w Codex](https://developers.openai.com/codex/mcp)

### Instalacja w Claude Code

Jeśli masz zainstalowany Claude Code, wpisz oba polecenia w terminalu:

```sh
claude plugin marketplace add soft-yoo/kaldrix-mcp-plugins
claude plugin install kaldrixprod@kaldrix
```

Otwórz nową sesję Claude Code, wpisz `/mcp` i wybierz serwer Kaldrix, aby się zalogować. Jeśli wolisz połączenie przez adres, wpisz `claude mcp add --transport http kaldrix https://api.kaldrix.pl/mcp` i zaloguj się tak samo przez `/mcp`. [Instrukcja wtyczek Claude Code](https://code.claude.com/docs/en/plugins/install) · [Instrukcja MCP w Claude Code](https://code.claude.com/docs/en/mcp)

<a name="claudeai-claude-desktop-i-cowork"></a>

### Claude, Claude Desktop i Cowork

Na koncie osobistym otwórz **Customize → Connectors**, wybierz **+ Add → Add custom connector** i wklej adres z Kaldrix. Wybierz **OAuth**. Jeśli Claude pyta o sposób rejestracji klienta, wybierz automatyczną rejestrację (DCR). Dodaj konektor i wybierz **Connect**, aby się zalogować.

W planach Team i Enterprise poproś osobę z wymaganymi uprawnieniami w Claude o dodanie konektora w **Organization settings → Connectors**. Potem otwórz **Customize → Connectors**, znajdź Kaldrix i wybierz **Connect** na swoim koncie. [Pomoc Claude](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)

### Instalacja w Gemini CLI

Jeśli masz zainstalowany Gemini CLI, wpisz polecenie w terminalu i potwierdź instalację:

```sh
gemini extensions install https://github.com/soft-yoo/kaldrix-mcp-plugins
```

Otwórz Gemini CLI, wpisz `/mcp auth kaldrix` i zaloguj się do Kaldrix. Gemini CLI wybiera paczkę wydania dla Twojego systemu. [Rozszerzenia Gemini CLI](https://geminicli.com/docs/extensions/) · [Logowanie MCP w Gemini CLI](https://geminicli.com/docs/tools/mcp-server/)

### Ręczne połączenie MCP

Jeśli Twoje narzędzie obsługuje zdalne połączenia MCP i OAuth, dodaj serwer o nazwie `Kaldrix` z adresem `https://api.kaldrix.pl/mcp` lub użyj **Kopiuj adres** w Kaldrix. Jeśli narzędzie pyta o rodzaj połączenia i logowania, wybierz **Streamable HTTP** i **OAuth**. Jeśli pyta o sposób rejestracji klienta, wybierz automatyczną rejestrację (DCR). Uruchom logowanie w narzędziu AI.

## Jak zaktualizować połączenie

Jeśli w narzędziu AI brakuje nowej funkcji, sprawdź sposób połączenia. Zainstalowana paczka może od czasu do czasu wymagać aktualizacji.

| Jak łączysz się z Kaldrix | Co zrobić |
| --- | --- |
| [Wtyczka Codex CLI](#połączenie-w-codex) | Wpisz `codex plugin marketplace upgrade kaldrix`, a potem `codex plugin add kaldrixprod@kaldrix`. Sprawdź wersję przez `codex plugin list` i otwórz nową sesję. |
| Przez adres serwera | Nie pobierasz nowego ZIP-a. W razie potrzeby odśwież listę narzędzi. W firmowej przestrzeni ChatGPT [poproś administratora o sprawdzenie i udostępnienie zmian](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt). |
| [Wtyczka Claude Code](https://code.claude.com/docs/en/discover-plugins) | Jeśli automatyczne aktualizacje są wyłączone, wpisz `claude plugin marketplace update kaldrix`, potem `claude plugin update kaldrixprod@kaldrix`. Uruchom nową sesję. |
| [Rozszerzenie Gemini CLI](https://geminicli.com/docs/extensions/reference/) | Wpisz `gemini extensions update kaldrixprod` i ponownie uruchom Gemini CLI. |
| Ręczna instalacja pliku ZIP | Porównaj zainstalowaną wersję z [najnowszym wydaniem](https://github.com/soft-yoo/kaldrix-mcp-plugins/releases/latest). Jeśli jest nowsze, pobierz plik dla swojego programu i zainstaluj go tak jak poprzednio. |

## Zaloguj się do właściwej firmy

1. Jeśli Kaldrix poprosi o logowanie, użyj własnego konta. Jeśli logujesz się hasłem, najpierw wybierz w Kaldrix **Mój profil → Bezpieczeństwo → Włącz kod z telefonu** i skonfiguruj aplikację do kodów. Przy logowaniu przez Google ten dodatkowy kod Kaldrix nie jest potrzebny.
2. Na ekranie zgody sprawdź firmę i zakres dostępu. Aby wypróbować przykłady z samym odczytem, wybierz **Odczyt** w potrzebnych obszarach i odznacz **Zapis i zmiany** oraz **Usuwanie** tam, gdzie te pola są zaznaczone. Kliknij **Zezwól na dostęp** i wróć do narzędzia AI.
3. W Kaldrix otwórz [**Serwer MCP → Klienci MCP**](https://app.kaldrix.pl/settings/mcp?tab=clients) i rozwiń **Zarządzaj moimi połączeniami**. Jeśli widzisz niewłaściwą firmę, kliknij **Odłącz** przy narzędziu, potwierdź i połącz się ponownie z właściwą firmą.

[Wróć do listy zakładek serwera MCP](#gdzie-co-znaleźć-w-kaldrix).

Asystent korzysta z dostępu, na który zezwolisz, w granicach Twoich aktualnych uprawnień w wybranej firmie. Dostępne narzędzia zależą również od włączonych funkcji i limitu użycia. Zmiany w danych firmy wymagają aktywnego abonamentu lub okresu próbnego. Wyłączenie połączeń AI w firmie blokuje jej połączonych asystentów.

<a name="przykładowe-polecenia"></a>

<a name="co-możesz-zrobić"></a>

## Wypróbuj na swoich projektach

Zastąp `Dom przy Dębowej` nazwą projektu, do którego masz dostęp. Jeśli narzędzie AI pyta, którego połączenia użyć, wybierz wtyczkę lub konektor Kaldrix.

| Co wpisać w rozmowie | Co otrzymasz |
| --- | --- |
| „Znajdź w Kaldrix projekty, których nazwa zawiera słowo Dom. Podaj ich nazwy i typy.” | Krótką listę pasujących projektów, które możesz otworzyć w Kaldrix. |
| „Znajdź aktualny kosztorys dla projektu Dom przy Dębowej. Podaj kwoty netto, VAT i brutto. Sprawdź ostrzeżenia i powiedz, których kontroli nie udało się wykonać.” | Kwoty do sprawdzenia przed wysłaniem oferty. Sprawdzenie ostrzeżeń może też wymagać dostępu do cen. |
| „Pokaż plan robót dla projektu Dom przy Dębowej. Podaj najbliższe etapy, ich terminy i opóźnienia widoczne w harmonogramie.” | Skrót najbliższych prac, jeśli projekt ma harmonogram i masz dostęp do jego odczytu. |
| „Na podstawie kosztorysu dla projektu Dom przy Dębowej przygotuj tutaj szkic krótkiego maila z ofertą. Chcę go przeczytać. Nie wysyłaj maila, nie zapisuj go w Kaldrix i nie twórz linku do udostępnienia.” | Tekst do przejrzenia i samodzielnego skopiowania. W tym przykładzie wystarczy dostęp do odczytu. |

## Dokąd trafiają dane

Kaldrix odczytuje i zapisuje dane firmy przez swój serwer MCP. Dostawca Twojego narzędzia AI może przetwarzać dane otrzymane w odpowiedzi na Twoje polecenie według własnych zasad. Gdy zlecisz przesłanie dużego pliku, Kaldrix udostępnia jednorazowy adres do magazynu plików. Paczki nie zawierają haseł ani tokenów dostępu.

[Pomoc](https://kaldrix.pl/integracje.html) · [Prywatność](https://kaldrix.pl/app-privacy.html) · [Warunki](https://kaldrix.pl/app-terms.html)

[![M8ven Score](https://m8ven.ai/badge/mcp/soft-yoo-kaldrix-mcp-plugins-xzklay)](https://m8ven.ai/mcp/soft-yoo-kaldrix-mcp-plugins-xzklay?s=readme)

<a name="license"></a>

## License / Licencja

Kaldrix is made by Soft-Yoo Piotr Kosmala. This repository is generated from the Kaldrix sources. The [MIT license](https://github.com/soft-yoo/kaldrix-mcp-plugins/blob/main/LICENSE) covers the files in this repository and its releases. The Kaldrix service and its MCP server are outside its scope.

Kaldrix tworzy Soft-Yoo Piotr Kosmala. Repozytorium powstaje automatycznie ze źródeł Kaldrix. [Licencja MIT](https://github.com/soft-yoo/kaldrix-mcp-plugins/blob/main/LICENSE) obejmuje pliki w repozytorium i jego wydaniach. Usługa Kaldrix i serwer MCP są poza zakresem tej licencji.
