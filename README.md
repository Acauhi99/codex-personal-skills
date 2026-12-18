# Skills pessoais

Skills pessoais usadas no Claude Code e reunidas para reutilização e controle de versão.

## Skills disponíveis

| Skill | Descrição |
| --- | --- |
| [`clear-output`](skills/clear-output/SKILL.md) | Escreva respostas claras e diretas. |
| [`dual-process-harness`](skills/dual-process-harness/SKILL.md) | Coordene a execução rápida com a análise deliberada. |
| [`completion-gate`](skills/completion-gate/SKILL.md) | Verifique os critérios antes de declarar uma alteração concluída. |
| [`pr-review`](skills/pr-review/SKILL.md) | Revise PRs, mostre os comentários propostos e aguarde autorização para enviá-los. |
| [`documentation-de-slop`](skills/documentation-de-slop/SKILL.md) | Revise documentação técnica para ganhar clareza, precisão e concisão. |
| [`referencias`](skills/referencias/SKILL.md) | Cite a origem das informações e a base das conclusões em toda resposta. |
| [`revisao-de-qualidade`](skills/revisao-de-qualidade/SKILL.md) | Verifique partes da entrega durante a execução e confira o resultado integrado ao concluir. |

Cada skill tem seu próprio diretório e um arquivo `SKILL.md` com o nome, a descrição e as instruções.

## Instalação no Claude Code

O Claude Code descobre skills pessoais em `~/.claude/skills`. Clone este repositório para um local estável e crie links dos diretórios das skills para esse diretório:

```sh
git clone https://github.com/Acauhi99/personal-skills.git "$HOME/dev/personal-skills"
cd "$HOME/dev/personal-skills"
mkdir -p "$HOME/.claude/skills"

for dir in skills/*/; do
  skill=$(basename "$dir")
  target="$HOME/.claude/skills/$skill"
  if [ -e "$target" ] || [ -L "$target" ]; then
    printf 'Já existe; confira antes de substituir: %s\n' "$target"
  else
    ln -s "$PWD/skills/$skill" "$target"
  fi
done
```

Os links usam este clone como origem. Atualize as skills com `git -C "$HOME/dev/personal-skills" pull --ff-only`. Quando o repositório ganhar uma skill nova, rode o laço de novo para criar o link dela.

## Licença

Estas skills são distribuídas sob a [licença MIT](LICENSE).
