# Regras do servarr-stack

Docker Compose com o ecossistema Servarr (Prowlarr, Sonarr, Radarr e companhia), o Plex e os serviços em volta, com configuração de fábrica e biblioteca vazia.

## Comandos

- Conferir o contrato: `python3 scripts/check-factory.py`
- Conferir o compose: `docker compose --env-file .env.example config -q`
- Subir: veja `README.md`, seção "Subir o stack"

## O que ler, e quando

| Arquivo | Leia quando |
| --- | --- |
| `README.md` | For mexer em serviço, porta, pasta ou na configuração de fábrica |
| `docs/PORTAINER.md` | For subir a stack no Portainer |
| `docs/SPEC.md`, `docs/MVP.md` e `docs/FORA-DE-ESCOPO.md` | Precisar do que o produto faz, da primeira versão ou do que fica de fora |
| Outros arquivos de `docs/` | Precisar de fontes de dados, riscos, stack sugerida ou planejamento |
| `_agents/skills/diario/SKILL.md` | For ler ou escrever no diário |
| `_agents/changelog/AAAA-MM.md` | Precisar saber o que já foi feito |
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
- **Pronto:** é o código em HML, no ar, testado e aprovado pelo Tiago. Antes disso, diga em que ponto está.
- **Escopo:** faça o que foi pedido. Se notar outra coisa que valha a pena, liste no fim e não mexa.
- **Segredo:** não vai para o git. O valor real fica no servidor.
- **Escrita:** português do Brasil correto, sem emoji, seta Unicode, aspas curvas nem travessão.

## Em caso de dúvida

Consulte a wiki da Infra antes de perguntar: `wiki/README.md` do `__Config-BigTech`. Valem para este projeto todos os temas dela e as regras gerais, que ficam em `_agents/regras/_geral/` do mesmo repo. Se a resposta não estiver lá, peça à Infra.

O que a diretriz não define, o projeto escolhe: linguagem, framework, bibliotecas e ferramentas. As skills, os MCPs e as regras só deste projeto ficam na `_agents` daqui.
