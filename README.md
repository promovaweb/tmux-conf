# promovaweb/tmux-conf

Configuracao simples e objetiva para usar tmux no dia a dia.

## O que este repositorio faz

- Define terminal com 256 cores.
- Ajusta indexacao de janelas e panes para iniciar em 1.
- Ativa mouse para scroll e selecao.
- Troca o prefixo padrao para `Ctrl+a`.
- Adiciona atalho para recarregar a configuracao (`Prefix + r`).

## Fazer backup da configuração atual (Recomendado)

Antes de instalar, é recomendável fazer um backup da sua configuração atual do tmux, caso ela exista:

```bash
[ -f ~/.tmux.conf ] && cp ~/.tmux.conf ~/.tmux.conf.bak
```

## Instalar e configurar em um unico comando

Execute o comando abaixo para:

1. Baixar o `tmux.conf` deste repositorio via curl.
2. Copiar para `~/.tmux.conf`.
3. Aplicar a configuracao na sessao atual (quando houver sessao tmux aberta).

```bash
curl -fsSL https://raw.githubusercontent.com/promovaweb/tmux-conf/main/tmux.conf -o ~/.tmux.conf && tmux source-file ~/.tmux.conf 2>/dev/null || true
```

Se o tmux ainda nao estiver instalado no sistema, instale primeiro usando o gerenciador de pacotes da sua distribuicao.

## Uso rapido

- Iniciar tmux:

```bash
tmux
```

- Recarregar configuracao manualmente:

```bash
tmux source-file ~/.tmux.conf
```
