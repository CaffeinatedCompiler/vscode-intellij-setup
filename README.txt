VS CODE - INTELLIJ-STYLE SETUP

Configured from your IntelliJ IDEA 2026.3 light appearance and standard Windows
keymap. Language tools match the Java/Spring Boot, Angular, and React/TypeScript
projects in your recent-project list. No project source files were changed.

INLINE BLAME, COMPLETION, AND ANALYSIS
Built-in Git blame shows the author, age, and commit subject beside the current
line in tracked files. Hover for details. No additional Git subscription is used.
Java completion, postfix completion, and chain completion are enabled; invoke
Ctrl+Space for completion. TypeScript auto-imports, diagnostics, and suggestion
actions are enabled. Unused code fades in the editor when reported by a language
service. Alt+Enter opens available fixes; Alt+0 opens the Problems panel.

SonarQube for IDE (formerly SonarLint) is installed for automatic local analysis
of files you work on, using standalone mode without a server connection.
Explicitly enabled rules: 95 Java and 51 TypeScript checks
cover unused code, simplifications, redundant syntax, collections/streams,
async code, and Spring annotations/proxies. Sonar defaults remain enabled.
See inspection-coverage.txt and inspection-rule-map.json for coverage and gaps.
sonarqube-rules.json is a mergeable analysis-only settings fragment.
ESLint uses each project's own configuration; no ESLint project rules were added.

Allow Maven import/indexing to finish for Java type-aware analysis. Some Java
analysis needs compiled classes, so build through your project's Maven wrapper
if required. Diagnostics appear while editing and available fixes use Alt+Enter.
Unused public methods and framework/reflection usages cannot be inferred with
the same coverage as IntelliJ's project-wide inspections. Not every diagnostic
has an automatic fix. No project build or live debug session was tested here.

FILES
settings.json     User preferences; no machine-specific paths or credentials.
keybindings.json  Windows/Linux shortcut corrections layered over the required
                  IntelliJ IDEA Keybindings extension.
extensions.json   Extensions to install (packs install their dependencies).
launch.json       Generic Java launch and local debugger attach examples.
intellij-light-palette.json  Reference colors extracted from IntelliJ's active
                            bundled Light scheme (not a VS Code settings file).
intellij-sql-highlighting-1.0.0.vsix  Local Java SQL grammar extension.
intellij-sql-highlighting/  Its complete editable JSON source and explanation.

FONT MATCHING
Verified against the open IntelliJ editor: JetBrains Mono, size 13, Regular,
ligatures off. VS Code uses an explicit 22-pixel editor line height to match
IntelliJ's visible spacing. Copying IntelliJ's 1.2 line-height value directly
produced much tighter 16-pixel lines in VS Code. Theme-specific overrides remove
the extra bold styling from code tokens to match IntelliJ's regular typography.

JAVA AND TYPESCRIPT COLORS
The palette is taken directly from IntelliJ IDEA 2026.3's active Light scheme
in intellij.platform.resources.jar, themes/expUI/expUI_lightScheme.xml:
keywords #0033B3, strings #067D17, numbers #1750EB, comments #8C8C8C,
fields #871094, declarations #00627A, annotations #9E880D, text #080808.
Syntax rules cover Java, TypeScript, and TSX; semantic rules distinguish
parameters from fields, annotations from classes, and declarations from calls.
Java static members retain italic styling. The UI theme itself is preserved.

TypeScript and TSX functions such as Angular signal(), computed(), and inject()
use black italic text, matching IntelliJ's global-function style. Instance
methods use IntelliJ's brown (#914C07), with declarations mapped to #00627A.
Classes, interfaces, types, enums, and parameters use regular black text;
type parameters use teal (#20999D). These rules are scoped to TypeScript/TSX
and the selected IntelliJ light theme.
Import aliases use regular black text. The installed TypeScript language service
does not provide semantic tokens on these import names, so JSON theme rules
cannot distinguish an imported function from an imported class there. IntelliJ's
function-only italics in import lists therefore remain a known difference.
The two IDEs do not classify every symbol identically: VS Code reports Angular
signal-valued fields (such as AccountComponent.deletionOpen) as ordinary
properties. IntelliJ uses a separate teal color there. Theme JSON cannot
distinguish those fields from other properties. Some method classifications
also differ; sharing the exact palette does not guarantee identical coloring
for every symbol. These are known limits, not changes to your source code.

JAVA SQL STRINGS
The included local grammar-only extension highlights common SQL statement
prefixes in Java strings and multiline text blocks. It uses the same IntelliJ
palette and has no executable extension code or database connection. It was
checked with VS Code's TextMate engine against SQL strings, SQL text blocks,
ordinary strings, and subsequent Java code. Detection is heuristic and does
not reproduce all of IntelliJ's database-aware SQL injection or validation.

USE ON ANOTHER MACHINE
1. Install a current version of VS Code.
2. Install the extensions. In PowerShell, from this export folder:

   (Get-Content ./extensions.json -Raw | ConvertFrom-Json).recommendations | ForEach-Object { code --install-extension $_ }

   Also install the included local SQL extension (not published on Marketplace):

   code --install-extension ./intellij-sql-highlighting-1.0.0.vsix

   Or use 'Extensions: Install from VSIX...' and select that file.

   If 'code' is unavailable, install each ID through VS Code's Extensions view.
   extensions.json can also be copied to a project's .vscode/extensions.json;
   this offers recommendations but does NOT install extensions automatically.
3. In the Command Palette, run 'Preferences: Open User Settings (JSON)'.
   Merge in settings.json, or replace the contents if starting fresh.
4. Run 'Preferences: Open Keyboard Shortcuts (JSON)' and merge/copy the array
   from keybindings.json. These overrides use Windows/Linux keys. On macOS,
   start with the keymap extension's native Mac mappings and adapt the overrides.
5. Install JetBrains Mono from https://www.jetbrains.com/lp/mono/ and restart
   VS Code. This PC has Regular, Bold, Italic, and Bold Italic installed per user
   from the local IntelliJ distribution. Otherwise a fallback font is used.
6. Install the JDK required by your project. Your current Spring backend targets
   Java 25, and Java 25 is available on this PC. If VS Code cannot discover your
   JDK, run 'Java: Configure Java Runtime' on the destination machine.
7. Open the project folder and let Java/Maven or Angular finish indexing.
   Select the appropriate Run and Debug configuration before using run shortcuts.

GENERIC RUN / DEBUG EXAMPLE
Copy launch.json to your project's .vscode/launch.json. If that file already
exists, merge its configurations array instead of replacing your configurations.
Install the Java extension pack and let the project finish importing first.

Java: Launch current file
Open the Java file containing your main method, then select this configuration
in Run and Debug. For Spring Boot, open your @SpringBootApplication main class.
To pin a particular class, replace ${file} with its fully qualified class name,
for example com.example.Application. For multi-module projects, add projectName
with the Java project name shown by VS Code if class selection is ambiguous.
Optional args and vmArgs fields accept program arguments and JVM options.

Java: Attach to localhost:5005
Use only when a local JVM is already running with a debugger listening on port
5005. This configuration attaches to that process; it does not start it.

These are generic examples, with no project names, credentials, environment
files, or build tasks. Adapt them to your project before relying on them.

USER FILE LOCATIONS (DEFAULT PROFILE)
Windows: %APPDATA%\Code\User\settings.json and keybindings.json
Linux:   ~/.config/Code/User/settings.json and keybindings.json
macOS:   ~/Library/Application Support/Code/User/settings.json and keybindings.json
For a named VS Code profile, use the commands above to edit that profile's files.

FAMILIAR SHORTCUTS (WINDOWS/LINUX)
Ctrl+Shift+A  Find action / Command Palette
Ctrl+Shift+N  Find file
Ctrl+N        Find symbol/class (language support required)
Ctrl+E        Recent files
Ctrl+B        Go to declaration
Alt+F7        Peek references / usages
Alt+Enter     Quick fix / intention actions
Shift+F6      Rename
Ctrl+Alt+L    Format
Ctrl+Alt+O    Organize imports
Ctrl+D        Duplicate line/selection
Ctrl+Y        Delete line
Alt+1         Explorer
Alt+F12       Terminal
Ctrl+K        Open Source Control (does not commit automatically)
Shift+F9      Start debugging
Shift+F10     Run without debugging
Ctrl+Shift+F12 Toggle editor-focused Zen Mode

Ctrl+K is now a single shortcut; it takes precedence over VS Code Ctrl+K chords.
The keymap's double-Shift searches files through Quick Open, not IntelliJ's
full Search Everywhere. Class search uses VS Code's workspace-symbol search.
IntelliJ Ultimate's inspections, database tools, and framework refactorings are
not reproduced exactly by this setup. Debug/run configurations remain specific
to each project. No database connections or run configurations were migrated.

Formatting remains manual; files save when focus changes. Java formatting uses
Red Hat Java, while web files use Prettier. Existing project formatter settings
and .editorconfig files should remain the source of truth. The trance-tracker
backend uses Spotless/google-java-format; its Maven formatter remains the final
authority because the VS Code Java formatter can produce different formatting.

REFERENCES
https://marketplace.visualstudio.com/items?itemName=k--kato.intellij-idea-keybindings
https://marketplace.visualstudio.com/items?itemName=compassak.intellij-idea-new-ui
https://code.visualstudio.com/docs/java/extensions
https://code.visualstudio.com/docs/sourcecontrol/history
https://docs.sonarsource.com/sonarqube-for-vs-code/using/rules
