# Eliza
A chatbot

Please check the ElizaReport.pdf for the extensive report.
Contributors: James Gallagher, and Eeshaan Sarda

Read about the original Eliza:
https://en.wikipedia.org/wiki/ELIZA

## 🎓 About

Written for **CS1006 P2** at the University of St Andrews (April 2020) as a **pair project**. The full write-up, with design notes and sample conversations, is in [ElizaReport.pdf](./ElizaReport.pdf).

## 💬 What it does

A console chatbot in the spirit of the original ELIZA. A main menu lets you talk to one of three personas:

1. **A psychotherapist** (Eliza)
2. **A tech support guy** (Joseph)
3. **Chandler Bing**, from *Friends*, who answers with sarcasm and jokes

A fourth option, **Write your own script!**, starts a script writer that builds a new persona. Type `bye` to end a conversation. The bot is only as good as its script, so unmatched input gets a default reply.

## 🧠 How it works

* `MainMenu` handles the menu and passes the chosen script file to `ElizaEngine`, or starts `ScriptWriter`.
* A persona is a JSON script (in [scripts/](./scripts)) with three parts: an initial sentence, a map of keywords to decomposition rules (patterns using `*` as a wildcard) to reassembly rules (replies), and a list of default responses.
* `ElizaEngine` splits your input into words, finds a keyword that has a matching decomposition rule, captures what the `*` wildcards matched, and fills those into a randomly chosen reassembly rule. For example, the rule `i remember *` can reply `do you often think of <the rest of your sentence>`.
* `ScriptWriter` asks for an initial sentence, then keywords, decomposition rules and reassembly rules (`xx` finishes each list), and saves the result as a `.json` file.

## ▶️ Run it

The project has a Gradle wrapper (main class `MainMenu`, dependencies `org.json` and `json-simple`):

```bash
./gradlew run
```

Needs a JDK (the engine uses `Files.readString`, so Java 11 or newer). The engine loads scripts from `../scripts/` relative to the working directory, so if the scripts are not found, run it from a directory next to `scripts/`, such as `src/`. These steps come from the build files and source; the program was not built or run when writing this README.
