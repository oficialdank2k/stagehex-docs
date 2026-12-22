# Instalação

O StageHex Classic é instalado pelo **StageHex Agent**, o app da StageHex que fica na bandeja do Windows ou na barra de menus do Mac. O Agent entra na sua conta, autoriza o computador e instala e atualiza o plugin no SketchUp.

{% hint style="info" %}
O StageHex Agent substitui o antigo StageHex Cloud. Se o Cloud ainda está instalado no seu computador, veja [Quem usava o StageHex Cloud](#quem-usava-o-stagehex-cloud).
{% endhint %}

***

## 1. Baixar o StageHex Agent

O StageHex Agent fica em **Downloads**, dentro da sua conta, para quem tem assinatura do StageHex Classic, inclusive no trial (veja [Planos](../../planos/README.md)).

1. Entre na sua conta em [stagehex.com](https://stagehex.com/account) e abra [Downloads](https://stagehex.com/account/downloads).
2. Baixe o instalador do StageHex Agent para o seu sistema.
3. Se quiser conferir o arquivo, compare o SHA-256 com o valor mostrado em Downloads. O passo a passo está em [Baixar e conferir o instalador](../../account/download-and-verify.md).

{% hint style="warning" %}
**Antes de instalar:**

* Conexão com a internet durante a instalação
* SketchUp 2025 ou superior instalado no computador (veja os [Requisitos do Sistema](../requisitos-do-sistema.md))
{% endhint %}

***

## 2. Instalar o Agent

{% tabs %}
{% tab title="Windows" %}
Execute o instalador baixado e siga as telas. Ao terminar, o StageHex Agent abre e aparece na bandeja do Windows, ao lado do relógio.
{% endtab %}

{% tab title="Mac" %}
Abra o arquivo `.dmg` e arraste o **StageHex Agent** para a pasta **Aplicativos**. Abra o Agent: ele aparece na barra de menus, no alto da tela.

Se o macOS avisar que não pode verificar o app, abra **Ajustes do Sistema › Privacidade e Segurança** e use **Abrir Mesmo Assim**.
{% endtab %}
{% endtabs %}

***

## 3. Entrar e autorizar o computador

Na primeira vez, o Agent pede para você entrar na sua conta pelo navegador e autorizar o computador. Veja [Autorizando](../autorizando/README.md).

***

## 4. Instalar o StageHex Classic

Depois de autorizado, o Agent mostra a lista de apps da sua conta neste computador. Na linha do **StageHex Classic**:

1. Feche o SketchUp.
2. Clique em **Instalar** e aguarde. O Agent instala o plugin no SketchUp.
3. Abra o SketchUp: as barras de ferramentas da StageHex aparecem (veja [Toolbar](../../visao-geral/plugin-sketchup/toolbar.md)).

O que a linha do StageHex Classic pode mostrar:

| O Agent mostra                     | O que fazer                                                                                                                             |
| ---------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| **Instalar**                       | O plugin ainda não está neste computador. Clique para instalar.                                                                         |
| **Atualizar**                      | Há uma versão nova. Veja [Atualização](../atualizacao/README.md).                                                                       |
| **Ativar**                         | O computador ainda não ocupa uma vaga da licença. Clique para ativar.                                                                   |
| **Sem vaga** e **Liberar vaga**    | A licença está cheia. Desative um computador que você não usa mais (veja [Transferir a licença](../../account/transfer-license.md)).   |
| **Sem assinatura ativa**           | A conta não tem assinatura ou trial ativo do Classic. Veja [Planos](../../planos/README.md).                                            |

***

## Quem usava o StageHex Cloud

O StageHex Cloud deixou de ser usado. Sua assinatura, sua licença e seus projetos continuam iguais. A troca leva poucos minutos:

1. Instale o StageHex Agent e entre com a sua conta (passos 1 a 3 acima).
2. Remova o StageHex Cloud. No Windows, o Agent percebe o Cloud e oferece **Remover o StageHex Cloud**: antes de remover, ele guarda uma cópia das configurações e dos modelos do plugin antigo, que o StageHex Classic usa na primeira abertura. Se preferir, desinstale o Cloud em **Configurações › Aplicativos** do Windows.
3. No Agent, instale o StageHex Classic (passo 4).

{% hint style="info" %}
A biblioteca de fixtures que o StageHex Cloud instalava no grandMA2 deixou de ser oferecida e sai junto com o Cloud. As exportações MA2 XML e cena MA3D continuam no StageHex Classic: veja [grandMA2](../../visao-geral/ma2/README.md).
{% endhint %}
