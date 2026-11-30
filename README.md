# Language Noob

Language Noob is a macOS vocabulary app for English and Japanese. Study on paper-style cards or in the terminal with shared local vocabulary and progress.

## Quick start

Open **LanguageNoob** from Applications, or start a terminal round from any directory.

```sh
language-noob study
```

Both clients use your saved language and combine new words with due reviews. The interfaces use Simplified Chinese, while words and examples keep their original language. Run `language-noob` without a command for help.

## Build and install

### Build from source

Use macOS 14 or later with Git, Bash, Python 3.9+, Swift 6.4 and a macOS 14 or newer SDK. Apple Command Line Tools provide the compiler and SDK. Install them with `xcode-select --install` if needed. The local build is verified on Apple Silicon. WebKit checks briefly open windows and require an unlocked graphical session. Node.js enables JavaScript syntax checks, and commit checks and CI require Gitleaks 8.30.1.

```sh
git clone https://github.com/3mukon/language-noob.git
cd language-noob
sh scripts/check.sh
```

The check builds and tests both clients with disposable data and a fake streaming service. It produces an unsigned development app at `dist/LanguageNoob.app` and a complete terminal package at `dist/language-noob/`.

### Desktop app

In Finder, move `dist/LanguageNoob.app` to `/Applications` and launch it there. For an update, quit the installed app first and replace its bundle with the new one. Launching an extra build bundle can create a second entry in the macOS application list. Open **关于 Language Noob** in the application menu to see the version of the running app.

### Terminal command

For a first installation, run these commands from the cloned repository.

```sh
mkdir -p "$HOME/.local/share" "$HOME/.local/bin"
mv dist/language-noob "$HOME/.local/share/"
ln -s "$HOME/.local/share/language-noob/bin/language-noob" "$HOME/.local/bin/language-noob"
```

Keep `bin`, `lib`, `Resources` and `LICENSE` together. To update, exit running terminal rounds, move the previous `~/.local/share/language-noob` directory aside, and move in the new package. The command symlink continues to point to that installation location.

If `~/.local/bin` is outside PATH, add this line once to `~/.zshrc` and open a new terminal. Running the line directly enables it in the current shell.

```sh
export PATH="$HOME/.local/bin:$PATH"
```

Verify with `language-noob --help`. You can also invoke `~/.local/bin/language-noob` by its full path.

## Study and review

New words appear first as reading cards and later as recall cards. Due reviews start with an assessment. Reveal an answer and choose a grade to save progress under the local SM-2 schedule. Browsing, reading and navigation leave grades unchanged. Ending a round keeps saved grades and clears its temporary card conversations.

On the desktop, swipe left for the next card and right for the previous card, or use the arrows or the **学习** menu. Ask follow-up questions on the smaller note attached to the current word card. The Study menu also opens library search, JSON import, statistics and language selection. Returning from the library restores the study position and temporary notes.

### Everyday terminal commands

```sh
language-noob study --lang en
language-noob study --lang ja
language-noob learn
language-noob review
language-noob search music --lang en
language-noob stats --lang en --json
language-noob config show --effective
```

Inside a round, enter `help` for available actions, `next` or `prev` to navigate, `reveal` to see an answer and `quit` to exit. The `--lang` flag applies to one command. Use `language-noob config set language ja` to change the saved language. [Terminal commands and configuration](Sources/LanguageNoobCLI/README.md)

## AI settings

Offline study works independently of AI. Use **AI 设置** in the application menu or `language-noob config` to set up incremental follow-up replies and vocabulary completion. Automatic mode discovers a local Codex or Claude Code installation and shows its effective values. Sign in to the local service separately. With an explicit local CLI, choose **跟随本机配置** to inherit its effort or select a level to override it. With Messages API or Responses API, enter the service's address and model and save the key through native settings or the terminal's hidden `config key set` prompt. An API connection can leave the effort to the service.

Each round reuses saved definitions, readings, parts of speech and examples, then queues its unique uncached words. Enrichment concurrency starts at one and can be set from one to eight. Use the Study menu or `enrich` to retry a word. Replacing a saved result requires confirmation, with `enrich --force` in the terminal. Library searches make no AI requests. [Word completion behavior](Sources/StudyRuntime/README.md#word-completion)

## Local data and updates

Both clients use `~/Library/Application Support/Language Noob` for vocabulary, enrichment, progress and ordinary settings. The `--data-directory <directory>` option provides isolated data. Replacing program packages preserves this data, including existing version-1 learning databases. API keys remain in macOS Keychain, scoped to their protocol and endpoint. Each open round keeps its own temporary context.

## Bundled dictionaries

Both dictionaries are included for offline use. Study, search and progress views use the selected language.

| Language | Source | Included entries | Contents and attribution |
|---|---|---:|---|
| English | [ECDICT](https://github.com/skywind3000/ECDICT) | 12,126 selected headwords | Pronunciation, Chinese meanings, localized parts of speech and difficulty/examination tags. Source distributed under MIT. |
| Japanese | [JLPT Vocabulary](https://github.com/Bluskyo/JLPT_Vocabulary), converted from [Jonathan Waller's JLPT Resources / Tanos](https://www.tanos.co.uk/jlpt/) | 8,505 records | Words, readings and JLPT levels, including five exact repetitions. Original vocabulary is credited under CC BY. The conversion repository uses MIT. |

The Japanese source supplies readings and JLPT levels. Chinese meanings, parts of speech and example sentences can be generated for study and saved separately. The original attribution specifies CC BY without a version. The twelve former sample entries are retained as migration fixtures.

Both packages ship pinned revisions, hashes and counts in the provenance metadata alongside the full vocabulary notices and transformations. [Dictionary sources](Sources/StudyRuntime/Resources/dictionary-sources.json), [dictionary notices](Sources/StudyRuntime/Resources/DictionaryNotices.txt)

## Documentation

Module ownership, architecture decisions and verification practices are indexed in the English project documentation. [Documentation index](docs/INDEX.md)

## License

Language Noob is licensed under MIT, copyright (c) 2026 3mukon. Bundled dictionary data retains the third-party terms described above. [Application license](LICENSE)
