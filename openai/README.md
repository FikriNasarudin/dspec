# OpenAI-specific skill source

`skills/dspec-in-chat/` supplies the document workflow for the existing DSpec
OpenAI plugin. It has no separate manifest, identity, or release archive.

Build the same package for ChatGPT web and desktop:

```sh
python3 scripts/pack_plugin.py --target openai --output /tmp/dspec-chatgpt
```

The packer puts this skill at `skills/dspec-in-chat/` alongside the eight canonical
DSpec skills in `dspec-openai.zip`, for nine OpenAI skills. The Claude archive and
repository-based coding-harness installs have eight skills.

v0.2.0 includes both `dspec-lite` for small repository-backed engineering tasks
and `dspec-in-chat` for document work. Engineering Lite checks the tools required
by its active phase; its Goldfish reviews still require isolated subagents.

`dspec-in-chat` uses same-context critique. Full workflows check the current
chat's tools before starting; independent review requires verified isolated
subagents. See the [design](../docs/designs/egm_chat.md) and
[testing instructions](../docs/codex.md#test-a-local-package).
