# my-skills

Coleção pessoal de skills para agentes de código. A primeira versão reúne o [ship-it 1.2.0 de Samuel Santos](https://github.com/samsantosb/ship-it/tree/546a94594fc1de8f96ac7c89f60638d9e196a725), sob [licença MIT](LICENSE). O [guia original](SHIP-IT.md) descreve o fluxo completo.

## Primeiro teste no Codex

Clone a coleção inteira, pois as skills consultam arquivos em [shared/](shared/).

```sh
git clone https://github.com/Mateuss18/my-skills.git
```

Abra um projeto de teste separado e substitua CAMINHO pelo caminho absoluto da coleção no pedido abaixo.

> Leia CAMINHO/my-skills/AGENTS.md e execute CAMINHO/my-skills/skills/create-product/SKILL.md em português. Quero um app para registrar copos de água e acompanhar uma meta diária. Use apenas arquivos locais neste projeto. Pare depois do documento de produto.

Compare o resultado com o [exemplo de hidratação](examples/hydration-app/). Para configurar um projeto real, comece por `/groundwork`. No Claude Code, experimente com `claude --plugin-dir ./my-skills` a partir da pasta que contém o clone. O nome interno do plugin continua sendo `ship-it`.

## Catálogo

| Skill | Quando usar |
| --- | --- |
| [`/groundwork`](skills/groundwork/SKILL.md) | Configurar ferramentas, idioma e validações do projeto |
| [`/make-guidelines`](skills/make-guidelines/SKILL.md) | Registrar convenções de engenharia |
| [`/create-product`](skills/create-product/SKILL.md) | Transformar uma ideia em documento de produto |
| [`/create-tasks`](skills/create-tasks/SKILL.md) | Dividir o escopo em tarefas verificáveis |
| [`/do-task`](skills/do-task/SKILL.md) | Implementar e testar uma tarefa |
| [`/watch-pr`](skills/watch-pr/SKILL.md) | Acompanhar revisão e integração contínua |
| [`/chaos-engineering`](skills/chaos-engineering/SKILL.md) | Testar falhas e casos extremos localmente |
| [`/watch-health`](skills/watch-health/SKILL.md) | Avaliar métricas após uma implantação |

| [`/design-ui-ux-especialista`](skills/design-ui-ux-especialista/SKILL.md) | Conceber, revisar e implementar interfaces web e mobile |

## Personalização

Use o [modelo](templates/skill.md) para criar uma pasta por skill em `skills/<nome>/SKILL.md`. Mantenha dados privados fora da coleção. Rode `python evals/check.py` para validar a estrutura. O verificador confere o inventário do ship-it e das skills independentes. Atualize o catálogo e o verificador ao ampliar a coleção.
