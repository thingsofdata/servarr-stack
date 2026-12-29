# Regras do servarr-stack

Docker Compose com o ecossistema Servarr (Prowlarr, Sonarr, Radarr e companhia), o Plex e os serviços em volta, com configuração de fábrica e biblioteca vazia.

## Comandos

- Conferir o compose e o contrato: `docker compose --env-file .env.example config --format json > _agents/sandbox/compose.json && python3 scripts/check-factory.py _agents/sandbox/compose.json`. Sem o JSON, o script não confere healthcheck nem rede e diz "ok" mesmo assim.
- Subir: veja `README.md`, seção "Subir o stack"

## O que ler, e quando

| Arquivo | Leia quando |
| --- | --- |
| `README.md` | For mexer em serviço, porta, pasta ou na configuração de fábrica |
| `docs/PORTAINER.md` | For subir a stack no Portainer |
| `docs/SPEC.md`, `docs/MVP.md` e `docs/FORA-DE-ESCOPO.md` | Precisar do que o produto faz, da primeira versão ou do que fica de fora |
| Outros arquivos de `docs/` | Precisar de fontes de dados, riscos, stack sugerida ou planejamento |
| `_agents/skills/diario/SKILL.md` | For ler ou escrever no diário |
| `_agents/changelog/` | Precisar saber o que já foi feito. Escolha o relato pelo nome |
| `_agents/mcps/README.md` | Precisar de um serviço externo |

Script, pasta e arquivo temporário vão em `_agents/sandbox/`, que não vai para o git. Tire de lá o que precisar ficar.

## Cuidados deste projeto

- O projeto está finalizado. Só retome quando o Tiago pedir.
- Instalação nova sobe com catálogo vazio: não adicione filme, série, música nem livro monitorado.
- `DATA_ROOT` fica em um único sistema de arquivos, senão os hardlinks param de funcionar.
- As versões do qBittorrent (`5.1.4`) e do Readarr (`0.4.18-develop`) são fixas de propósito; o motivo está nas notas do `README.md`.
- Chave de API, senha e cookie de indexer não vão para o git.

## Diretrizes da empresa

Resumo do que vale para todos os projetos. Quem define e altera é a Infra, no repo `tiagoassun/__Config-BigTech`. Daqui ele é só leitura.

- **Permissão:** trabalhe em branch própria e leve para `dev` por PR, com liberdade. Para `hml` e `main`, peça antes o ok do Tiago, porque são homologação e produção.
- **Testes:** rode as duas conferências acima a cada mudança. Se algo falhar, diga o que falhou.
- **CI e deploy:** todo PR confere o compose e o contrato no GitHub, por `.github/workflows/testes.yml`. Se falhar, corrija antes do merge; PR sem esse resultado conta como não testado. Mudou o comando aqui, mude lá. O deploy automático está desligado: não crie.
- **Revisão:** todo PR, de código ou de documento, passa antes por um segundo Claude. Abra um subagente que não participou da conversa e diga a ele o repo, a branch, a base e o objetivo, sem a sua conclusão. Ele só lê e procura defeito. Confira cada achado, corrija os defeitos, deixe de fora o que for gosto, rode os testes de novo e devolva ao mesmo revisor, até ele não achar mais defeito. Se na terceira volta ainda sobrar algum, pare e conte ao Tiago. Escreva no PR o que foi achado, o que foi corrigido e o que ficou.
- **Pronto:** é o código em HML, no ar, testado e aprovado pelo Tiago. Antes disso, diga em que ponto está.
- **Escopo:** faça o que foi pedido. Se notar outra coisa que valha a pena, liste no fim e não mexa.
- **Segredo:** não vai para o git. O valor real fica no servidor.
- **Escrita:** português do Brasil correto, sem emoji, seta Unicode, aspas curvas nem travessão.

## Em caso de dúvida

Consulte a wiki da Infra antes de perguntar: `wiki/README.md` do `__Config-BigTech`. Na nuvem, abra com a ferramenta `add_repo`, pedindo leitura de `tiagoassun/__Config-BigTech`; no PC, use o clone. Valem para este projeto todos os temas dela e as regras gerais, que ficam em `_agents/regras/_geral/` do mesmo repo. Se a resposta não estiver lá, peça à Infra.

O que a diretriz não define, o projeto escolhe: linguagem, framework, bibliotecas e ferramentas. As skills, os MCPs e as regras só deste projeto ficam na `_agents` daqui.
