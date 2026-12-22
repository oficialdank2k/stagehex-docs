---
description: "Onde ficam as versões de cada app e como conferir o arquivo pelo SHA-256."
---

# Baixar e conferir o instalador

Em [Downloads](https://stagehex.com/account/downloads) ficam o StageHex Agent e os apps que a sua assinatura libera, com notas de versão, requisitos e o SHA-256 de cada arquivo.

## Estável e beta

- A versão **estável** é a recomendada para trabalho.
- A versão **beta**, quando existe, traz recursos em teste. Não use em projetos de produção.
- As três versões estáveis anteriores continuam disponíveis em **Versões anteriores**.

## Conferir o SHA-256 no Windows

1. Baixe o instalador e copie o SHA-256 mostrado em Downloads.
2. Abra o PowerShell na pasta do arquivo e rode `Get-FileHash .\nome-do-arquivo.exe -Algorithm SHA256`.
3. Compare o resultado com o valor de Downloads. Se for diferente, não instale: baixe de novo ou [abra um chamado](https://stagehex.com/account/support/new).

## Aviso de versão nova

Avisamos em Notificações quando sai uma versão estável de um app da sua assinatura. O aviso por e-mail é opcional: ligue ou desligue em **Configurações › Preferências**.
