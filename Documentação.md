Commit "Polimento do aplicativo"

Adicionei imagem acima dos botões da sidebar
- src/main/resources/app/icons/app.png

ícones adicionar-meta e retirar-meta adicionados
- src/main/resources/app/icons/categoria/adicionar-meta.png
- src/main/resources/app/icons/categoria/retirar-meta.png

ícones compras e educação bugados
- Estavam em tamanho errado, 24px --> 64px

Removi barra de rolagem Metas
- listMetas com classe no-scroll - main.fxml
- Classe no-scroll - Base.css

Melhoria texto botões "Nova" para nova transação e nova meta
- Especificando "Nova Transação" e "Nova Meta" - main.fxml

Afinei ícone transação que tinha linha mais grossa que os demais
- src/main/resources/app/icons/transação.png

Adicionei ícone nas telas de nova transação e nova meta
- Criei 2 métodos setTransacaoIcon e setMetaIcon - IconManager.java
- Adicionei os métodos em abrirDialogNovaTransacao, abrirDetalhesTransacao, abrirDialogNovaMeta e abrirDetalhesMeta - MainController.java

Diminui tela "Nova Meta"
- 900x600 -> 500x420 - meta_dialog.fxml

Resolvi bug aonde não era possível adicionar nem retirar valor da meta
- Tamanho de tela redimensionável: false -> true
- 500x550 -> 500x700 - transacao_dialog.fxml"
