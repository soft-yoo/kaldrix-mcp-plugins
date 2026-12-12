# Kaldrix 3D Construction & Cost Estimation: MCP plugins for AI assistants

[English](#kaldrix-3d-construction--cost-estimation-mcp-plugins-for-ai-assistants) · [Polski](#pluginy-kaldrix-dla-asystentów-ai)

[Kaldrix](https://kaldrix.pl/en.html) helps construction teams manage projects, model buildings in 3D and prepare estimates.

## When is a connection enough?

**To check an amount**, connect your AI app to the Kaldrix MCP server at `https://api.kaldrix.pl/mcp`. Sign in to Kaldrix with OAuth, choose your company and grant read access. You can now ask “What’s the gross total on the current estimate for Oak House?” You can skip the ZIP file.

**To review the estimate before sending an offer**, the Kaldrix plugin can guide your assistant step by step. Try “Check the totals on the Oak House estimate and explain any warnings. Don’t change or send anything.” The assistant finds the project, asks which estimate to use if several match, then checks the amounts and warnings. Without access to prices, the assistant should flag any checks it couldn’t run. The plugin uses the same MCP server and grants no extra access.

**What should I download?** In ChatGPT on the web or Claude, add the Kaldrix server address. For Claude Code, Gemini CLI or Codex, [choose your tool](#choose-your-ai-tool) for installation steps and optional downloads.

### What the terms mean

- **MCP** (Model Context Protocol) is the standard your AI app uses to talk to Kaldrix. The **Kaldrix MCP server** provides **MCP tools**. Each tool handles one action, such as listing the estimates for a project.
- A **connector** links your AI app to that server. ChatGPT calls a connection by address a plugin, too.
- A **skill** guides the assistant through a task step by step. The **Kaldrix plugin** bundles the connection settings with five skills for reviewing projects, checking estimates, pricing services, managing construction work and modelling buildings.
- An **extension** adds features to an app. You can already install Kaldrix as a Gemini CLI extension.
- An **agent** can choose tools and use them in sequence to complete a task. Give the task to your connected assistant. In Kaldrix, **Tools → Agents** shows a preview marked **In testing**. You can’t assign tasks there yet, even with MCP enabled.

We are working on listings in the official AI marketplaces. Each provider will make its listing available after approval. You can connect now using the steps below.

[Downloads](https://github.com/soft-yoo/kaldrix-mcp-plugins/releases/latest) · [Updates](#how-to-update) · [Example requests](#try-it-on-your-own-projects)

[![M8ven Score](https://m8ven.ai/badge/mcp/soft-yoo-kaldrix-mcp-plugins-xzklay)](https://m8ven.ai/mcp/soft-yoo-kaldrix-mcp-plugins-xzklay?s=readme)

## Set up your company in Kaldrix

1. Sign in to [Kaldrix](https://app.kaldrix.pl/) and select the company you want to connect. Check that the **AI** feature is on in **Subscription → Features**. If it is off, ask the company owner to check the plan and enable it.
2. Open [**Tools → MCP server**](https://app.kaldrix.pl/settings/mcp) or **Company settings → MCP server**. Select **Connection**. If connections are off, ask someone with full access to **Company details and settings** to enable them and confirm the change for the company.
3. Choose your AI tool to see connection instructions and available plugins. If it asks for a server URL, use **Copy address** in Kaldrix. The public Kaldrix address is `https://api.kaldrix.pl/mcp`.

**Older versions of Kaldrix** used **Agents → Add an agent → Connectors**.

## Choose your AI tool

The ZIPs contain connection settings and instructions that help your assistant work with Kaldrix. Your company data stays out of the download. You sign in and choose the company when you connect. If you use an install command below, it downloads the package for you.

On GitHub, use the named files under **Releases → Assets**. The green **Code → Download ZIP** button downloads a copy of the repository.

| AI tool | How to connect | Package |
| --- | --- | --- |
| ChatGPT in a browser | [Add a custom MCP server](#chatgpt-web) | Connect by address |
| Codex | [Connect from Codex](#codex) | Optional instructions in [kaldrix-chatgpt.zip](https://github.com/soft-yoo/kaldrix-mcp-plugins/releases/latest/download/kaldrix-chatgpt.zip) |
| Claude Code | [Install the plugin](#claude-code) | [kaldrix-claude.zip](https://github.com/soft-yoo/kaldrix-mcp-plugins/releases/latest/download/kaldrix-claude.zip) |
| Claude, Claude Desktop and Cowork | [Add a custom connector](#claude-claude-desktop-and-cowork) | Connect by address |
| Gemini CLI | [Install the extension](#gemini-cli) | [kaldrix-gemini.zip](https://github.com/soft-yoo/kaldrix-mcp-plugins/releases/latest/download/kaldrix-gemini.zip) |
| Another MCP client | [Connect by address](#manual-mcp-connection) | Connect by address |

See the [latest release](https://github.com/soft-yoo/kaldrix-mcp-plugins/releases/latest) for all downloads and the `SHA256SUMS` file. To verify downloaded ZIP files, place them next to that file and run `sha256sum -c SHA256SUMS --ignore-missing`.

<a name="chatgpt-and-codex"></a>

### ChatGPT (web)

OpenAI documents full custom MCP support on ChatGPT web for Business, Enterprise and Edu workspaces. In Business, an admin or owner creates the connection. In Enterprise or Edu, a workspace admin can also give selected members permission to create it. If Kaldrix has already been made available in your workspace, find it under **Plugins** and connect with your own Kaldrix account.

1. Open **Plugins**, select **+** and choose **Add custom MCP server**.
2. Name it `Kaldrix`, paste the HTTPS address from Kaldrix and choose **OAuth** for sign-in. Review the warning, then select **Create as a plugin**.
3. Install and connect the plugin. When Kaldrix opens in your browser, [sign in and select the company](#sign-in-to-the-right-company). In a new conversation, type `@` and choose the Kaldrix plugin.

If the option to add a server is missing, check your workspace permissions. Workspaces with the older interface can follow OpenAI’s **Legacy custom app configuration** instructions. [OpenAI Help Center](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt)

### Codex

In the terminal, run these commands to add the server and open sign-in in your browser. If the first command already completed OAuth, you can skip the second.

```sh
codex mcp add kaldrix --url https://api.kaldrix.pl/mcp
codex mcp login kaldrix
```

Open a new Codex session and enter `/mcp` to check the connection. If you use the desktop app on the same Codex host, you can set it up under **Settings → MCP servers → Add server** with **Streamable HTTP**, then save, restart and choose **Authenticate** if prompted. [Codex MCP documentation](https://developers.openai.com/codex/mcp)

If you want the bundled Kaldrix instructions, extract `kaldrix-chatgpt.zip` and add the extracted plugin to a local Codex marketplace. Follow OpenAI’s plugin setup instructions, then install Kaldrix from that marketplace and sign in when prompted. [OpenAI plugin setup](https://developers.openai.com/plugins/build/plugins)

<a name="claude"></a>

### Claude Code

With Claude Code installed, run both commands in a terminal:

```sh
claude plugin marketplace add soft-yoo/kaldrix-mcp-plugins
claude plugin install kaldrixprod@kaldrix
```

Open a new Claude Code session, enter `/mcp` and choose the Kaldrix server to sign in. To connect by address instead of installing the plugin, run `claude mcp add --transport http kaldrix https://api.kaldrix.pl/mcp` and use the same `/mcp` sign-in. [Claude Code plugin guide](https://code.claude.com/docs/en/plugins/install) · [Claude Code MCP guide](https://code.claude.com/docs/en/mcp)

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
| By server address | No ZIP to replace. Refresh the tools in your AI app if needed. In a shared ChatGPT workspace, [ask an admin to review and publish tool changes](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt). |
| [Claude Code plugin](https://code.claude.com/docs/en/discover-plugins) | If automatic updates are off, run `claude plugin marketplace update kaldrix`, then `claude plugin update kaldrixprod@kaldrix`. Start a new session. |
| [Gemini CLI extension](https://geminicli.com/docs/extensions/reference/) | Run `gemini extensions update kaldrixprod` and restart Gemini CLI. |
| Manually installed ZIP | Compare the installed version with the [latest release](https://github.com/soft-yoo/kaldrix-mcp-plugins/releases/latest). If newer, download the file for your tool and repeat its installation steps. |

## Sign in to the right company

1. Sign in on the Kaldrix page opened by your AI tool, using your own account. If you use a password, first use **My Profile → Security → Turn on the phone code** in Kaldrix to set up an authenticator app on your phone. Google sign-in skips the extra Kaldrix code.
2. On the consent screen, check the selected company and the requested access. To try the examples with read-only access, select **Read** in the areas you want to use and clear **Create and edit** and **Delete** wherever they are selected. Confirm with **Allow access** and return to your AI tool.
3. Open **MCP server → MCP clients** in Kaldrix to manage your connections. If you chose the wrong company, select your tool, choose **Disconnect tool** and reconnect to the right company.

Use **Live** to follow current activity and **History** to review past operations. If you have access to billing and usage, check your daily limit under **Usage**.

The assistant works within the access you grant and the permissions you currently have in the selected company. Available tools also depend on enabled features and usage limits. Changes to company data require an active plan or trial. Turning off AI connections for the company blocks its connected assistants.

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

[English](#kaldrix-3d-construction--cost-estimation-mcp-plugins-for-ai-assistants) · [Polski](#pluginy-kaldrix-dla-asystentów-ai)

[Kaldrix](https://kaldrix.pl/) pomaga firmom budowlanym prowadzić projekty, modelować budynki w 3D i przygotowywać kosztorysy.

## Kiedy wystarczy samo połączenie?

**Chcesz sprawdzić kwotę?** Połącz swoje narzędzie AI z serwerem MCP Kaldrix pod adresem `https://api.kaldrix.pl/mcp`. Zaloguj się do Kaldrix przez OAuth, wybierz firmę i zezwól na odczyt danych. Poproś „Podaj kwotę brutto z aktualnego kosztorysu projektu Dom przy Dębowej”. Nie musisz pobierać pliku ZIP.

**Chcesz sprawdzić kosztorys przed wysłaniem oferty?** Wtyczka Kaldrix podpowiada asystentowi, co zrobić krok po kroku. Poproś „Sprawdź kwoty w kosztorysie projektu Dom przy Dębowej i wyjaśnij ostrzeżenia. Niczego nie zmieniaj ani nie wysyłaj”. Asystent znajdzie projekt, a jeśli pasuje kilka kosztorysów, zapyta, który wybrać. Potem sprawdzi kwoty i ostrzeżenia. Jeśli nie ma dostępu do cen, powinien wskazać, czego nie udało się sprawdzić. Wtyczka korzysta z tego samego serwera MCP i nie zwiększa uprawnień.

**Co pobrać?** W ChatGPT w przeglądarce i w Claude wystarczy adres serwera Kaldrix. Jeśli używasz Claude Code, Gemini CLI lub Codexa, [wybierz swoje narzędzie](#wybierz-narzędzie-ai) i sprawdź sposób instalacji.

### Co oznaczają te nazwy?

- **MCP** (Model Context Protocol) to standard, dzięki któremu aplikacja AI może porozumieć się z Kaldrix. **Serwer MCP Kaldrix** udostępnia **narzędzia MCP**. Każde służy do jednej czynności, np. wyświetlenia listy kosztorysów projektu.
- **Konektor** łączy Twoją aplikację AI z serwerem. W ChatGPT nazwę „plugin” zobaczysz też przy połączeniu przez adres.
- **Skill** to instrukcja, która prowadzi asystenta przez zadanie krok po kroku. **Wtyczka Kaldrix** (plugin) zawiera ustawienia połączenia i pięć takich instrukcji. Pomagają sprawdzić stan projektu, przejrzeć kosztorys, wycenić usługi, prowadzić budowę i tworzyć model budynku.
- **Rozszerzenie** dodaje funkcje do programu. Już dziś możesz zainstalować Kaldrix jako rozszerzenie Gemini CLI.
- **Agent** potrafi dobrać narzędzia i wykonać kolejne kroki zadania. Zleć zadanie asystentowi w podłączonym narzędziu AI. W Kaldrix wybierz **Narzędzia → Agenci**. Zobaczysz zapowiedź **W trakcie testów**. Nie możesz tam jeszcze zlecać zadań, nawet po włączeniu MCP.

Pracujemy nad publikacją konektorów w oficjalnych katalogach narzędzi AI. Pojawią się w nich po akceptacji przez dostawców. Już teraz możesz skorzystać z poniższych instrukcji.

[Paczki do pobrania](https://github.com/soft-yoo/kaldrix-mcp-plugins/releases/latest) · [Aktualizacje](#jak-zaktualizować-połączenie) · [Przykładowe polecenia](#wypróbuj-na-swoich-projektach)

## Ustaw firmę w Kaldrix

1. Zaloguj się do [Kaldrix](https://app.kaldrix.pl/) i wybierz firmę, którą chcesz połączyć. Sprawdź w **Subskrypcja → Funkcje**, czy moduł **AI** jest włączony. Jeśli jest wyłączony, poproś właściciela firmy o sprawdzenie planu i włączenie modułu.
2. Wybierz [**Narzędzia → Serwer MCP**](https://app.kaldrix.pl/settings/mcp) lub **Ustawienia firmy → Serwer MCP**. Otwórz zakładkę **Połączenie**. Jeśli połączenia są wyłączone, poproś osobę z pełnym dostępem do **Danych i ustawień firmy** o ich włączenie i potwierdzenie zmiany dla całej firmy.
3. Wybierz narzędzie AI, aby zobaczyć instrukcje połączenia i dostępne wtyczki. Jeśli poprosi o adres serwera, użyj przycisku **Kopiuj adres** w Kaldrix. Publiczny adres Kaldrix to `https://api.kaldrix.pl/mcp`.

**W starszych wersjach Kaldrix** wybierz **Agenci → Dodaj agenta → Konektory**.

## Wybierz narzędzie AI

Paczka ZIP zawiera ustawienia połączenia i instrukcje, które pomagają asystentowi pracować z Kaldrix. Nie zawiera danych Twojej firmy. Przy łączeniu zalogujesz się i wybierzesz firmę. Jeśli użyjesz polecenia instalacji z tej strony, program sam pobierze paczkę.

Na GitHubie szukaj plików o nazwach z tabeli w **Releases → Assets**. Zielony przycisk **Code → Download ZIP** pobiera kopię całego repozytorium.

| Narzędzie AI | Jak podłączyć | Paczka |
| --- | --- | --- |
| ChatGPT w przeglądarce | [Dodaj własny serwer MCP](#chatgpt-w-przeglądarce) | Połączenie przez adres |
| Codex | [Podłącz w Codex](#połączenie-w-codex) | Opcjonalne instrukcje w [kaldrix-chatgpt.zip](https://github.com/soft-yoo/kaldrix-mcp-plugins/releases/latest/download/kaldrix-chatgpt.zip) |
| Claude Code | [Zainstaluj wtyczkę](#instalacja-w-claude-code) | [kaldrix-claude.zip](https://github.com/soft-yoo/kaldrix-mcp-plugins/releases/latest/download/kaldrix-claude.zip) |
| Claude, Claude Desktop i Cowork | [Dodaj własny konektor](#claude-claude-desktop-i-cowork) | Połączenie przez adres |
| Gemini CLI | [Zainstaluj rozszerzenie](#instalacja-w-gemini-cli) | [kaldrix-gemini.zip](https://github.com/soft-yoo/kaldrix-mcp-plugins/releases/latest/download/kaldrix-gemini.zip) |
| Inne narzędzie MCP | [Połącz przez adres](#ręczne-połączenie-mcp) | Połączenie przez adres |

W [najnowszym wydaniu](https://github.com/soft-yoo/kaldrix-mcp-plugins/releases/latest) znajdziesz wszystkie pliki i listę sum kontrolnych `SHA256SUMS`. Aby sprawdzić pobrane paczki ZIP, umieść je obok tego pliku i wpisz `sha256sum -c SHA256SUMS --ignore-missing`.

### ChatGPT (w przeglądarce)

Według OpenAI pełna obsługa własnych serwerów MCP w przeglądarce jest dostępna w przestrzeniach ChatGPT Business, Enterprise i Edu. W Business połączenie dodaje administrator lub właściciel. W Enterprise i Edu administrator może też dać wybranym osobom dostęp do tej opcji. Jeśli Kaldrix jest już dostępny w Twojej przestrzeni, znajdź go w **Plugins** i połącz z własnym kontem Kaldrix.

1. Otwórz **Plugins**, wybierz **+**, a następnie **Add custom MCP server**.
2. Wpisz nazwę `Kaldrix`, wklej adres HTTPS z Kaldrix i wybierz logowanie przez **OAuth**. Przeczytaj ostrzeżenie i wybierz **Create as a plugin**.
3. Zainstaluj i połącz wtyczkę. Gdy w przeglądarce otworzy się Kaldrix, [zaloguj się i wybierz firmę](#zaloguj-się-do-właściwej-firmy). W nowej rozmowie wpisz `@` i wybierz wtyczkę Kaldrix.

Jeśli nie widzisz opcji dodania serwera, sprawdź swoje uprawnienia w przestrzeni ChatGPT. Dla starszego widoku OpenAI opisuje osobną ścieżkę w sekcji **Legacy custom app configuration**. [Pomoc OpenAI](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt)

### Połączenie w Codex

Wpisz poniższe polecenia w terminalu, aby dodać serwer i otworzyć logowanie w przeglądarce. Jeżeli logowanie przez OAuth odbyło się już przy dodawaniu serwera, pomiń drugie polecenie.

```sh
codex mcp add kaldrix --url https://api.kaldrix.pl/mcp
codex mcp login kaldrix
```

Otwórz nową sesję Codex i wpisz `/mcp`, aby sprawdzić połączenie. Jeśli korzystasz z aplikacji komputerowej na tym samym komputerze, możesz dodać serwer w **Settings → MCP servers → Add server**. Wybierz **Streamable HTTP**, zapisz, uruchom aplikację ponownie i wybierz **Authenticate**, gdy pojawi się prośba o logowanie. [Instrukcja MCP w Codex](https://developers.openai.com/codex/mcp)

Jeśli chcesz używać gotowych instrukcji pracy z Kaldrix, rozpakuj `kaldrix-chatgpt.zip` i dodaj rozpakowaną wtyczkę do lokalnego katalogu wtyczek Codex według instrukcji OpenAI. Zainstaluj Kaldrix z tego katalogu i zaloguj się, gdy narzędzie o to poprosi. [Instrukcja wtyczek OpenAI](https://developers.openai.com/plugins/build/plugins)

### Instalacja w Claude Code

Jeśli masz zainstalowany Claude Code, wpisz oba polecenia w terminalu:

```sh
claude plugin marketplace add soft-yoo/kaldrix-mcp-plugins
claude plugin install kaldrixprod@kaldrix
```

Otwórz nową sesję Claude Code, wpisz `/mcp` i wybierz serwer Kaldrix, aby się zalogować. Jeśli wolisz połączenie przez adres, wpisz `claude mcp add --transport http kaldrix https://api.kaldrix.pl/mcp` i zaloguj się tak samo przez `/mcp`. [Instrukcja wtyczek Claude Code](https://code.claude.com/docs/en/plugins/install) · [Instrukcja MCP w Claude Code](https://code.claude.com/docs/en/mcp)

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
| Przez adres serwera | Nie pobierasz nowego ZIP-a. W razie potrzeby odśwież listę narzędzi. W firmowej przestrzeni ChatGPT [poproś administratora o sprawdzenie i udostępnienie zmian](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt). |
| [Wtyczka Claude Code](https://code.claude.com/docs/en/discover-plugins) | Jeśli automatyczne aktualizacje są wyłączone, wpisz `claude plugin marketplace update kaldrix`, potem `claude plugin update kaldrixprod@kaldrix`. Uruchom nową sesję. |
| [Rozszerzenie Gemini CLI](https://geminicli.com/docs/extensions/reference/) | Wpisz `gemini extensions update kaldrixprod` i ponownie uruchom Gemini CLI. |
| Ręczna instalacja pliku ZIP | Porównaj zainstalowaną wersję z [najnowszym wydaniem](https://github.com/soft-yoo/kaldrix-mcp-plugins/releases/latest). Jeśli jest nowsze, pobierz plik dla swojego programu i zainstaluj go tak jak poprzednio. |

## Zaloguj się do właściwej firmy

1. Na stronie Kaldrix otwartej przez narzędzie AI zaloguj się na własne konto. Jeśli logujesz się hasłem, najpierw wybierz w Kaldrix **Mój profil → Bezpieczeństwo → Włącz kod z telefonu** i skonfiguruj aplikację do kodów. Przy logowaniu przez Google ten dodatkowy kod Kaldrix nie jest potrzebny.
2. Na ekranie zgody sprawdź firmę i zakres dostępu. Aby wypróbować przykłady z samym odczytem, wybierz **Odczyt** w potrzebnych obszarach i odznacz **Zapis i zmiany** oraz **Usuwanie** tam, gdzie te pola są zaznaczone. Kliknij **Zezwól na dostęp** i wróć do narzędzia AI.
3. W Kaldrix otwórz **Serwer MCP → Klienci MCP**, aby zarządzać swoimi połączeniami. Jeśli widzisz niewłaściwą firmę, wybierz narzędzie, kliknij **Odłącz narzędzie** i połącz się ponownie z właściwą firmą.

Zakładka **Na żywo** pokazuje bieżące działania, a **Historia** wcześniejsze operacje. Jeśli masz dostęp do rozliczeń i użycia, **Użycie** pokaże Ci dzienny limit.

Asystent korzysta z dostępu, na który zezwolisz, w granicach Twoich aktualnych uprawnień w wybranej firmie. Dostępne narzędzia zależą również od włączonych funkcji i limitu użycia. Zmiany w danych firmy wymagają aktywnego abonamentu lub okresu próbnego. Wyłączenie połączeń AI w firmie blokuje jej połączonych asystentów.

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

## License / Licencja

Kaldrix is made by Soft-Yoo Piotr Kosmala. This repository is generated from the Kaldrix sources. The [MIT license](https://github.com/soft-yoo/kaldrix-mcp-plugins/blob/main/LICENSE) covers the files in this repository and its releases. The Kaldrix service and its MCP server are outside its scope.

Kaldrix tworzy Soft-Yoo Piotr Kosmala. Repozytorium powstaje automatycznie ze źródeł Kaldrix. [Licencja MIT](https://github.com/soft-yoo/kaldrix-mcp-plugins/blob/main/LICENSE) obejmuje pliki w repozytorium i jego wydaniach. Usługa Kaldrix i serwer MCP są poza zakresem tej licencji.
