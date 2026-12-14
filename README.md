# 🛒 Cadastro de Produtos

Uma página web simples para **cadastrar, buscar e filtrar produtos**, feita com HTML, CSS e JavaScript puro (sem frameworks).

O projeto nasceu de uma sequência de atividades de aula: primeiro um formulário em HTML, depois a estilização com CSS e, por fim, a interação com JavaScript. Aqui ele aparece em uma versão mais completa.

## 📋 O que o projeto faz

- **Cadastra produtos** com nome, preço, validade e categoria.
- **Mostra os produtos em uma tabela**, com o preço formatado em reais (R$) e a data no formato `dd/mm/aaaa`.
- **Busca por nome** enquanto você digita.
- **Filtra por categoria** (Todos, Eletrônicos ou Periféricos).
- **Mostra uma mensagem de sucesso** quando um produto é salvo.
- **Avisa quando nada é encontrado** ("Nenhum produto encontrado.").
- A tabela já começa com 5 produtos de exemplo.

## 🛠️ Tecnologias usadas

- **HTML5**: estrutura da página, com tags semânticas (`main`, `section`, `footer`)
- **CSS3**: layout com Flexbox e estilo da interface
- **JavaScript**: lógica de cadastro, busca, filtro e exibição da tabela

## 📁 Estrutura do projeto

```
.
├── index.html   # estrutura da página (formulário, busca e tabela)
├── style.css    # estilos da página
├── script.js    # lógica do cadastro, busca e filtro
└── README.md    # este arquivo
```

## ▶️ Como executar

Não precisa instalar nada. É só:

1. Baixe ou clone o repositório:
   ```bash
   git clone https://github.com/matheusalmeidadevv/Amazon-Cadastro-De-Produtos.git
   ```
2. Abra a pasta do projeto.
3. Dê dois cliques no arquivo `index.html` para abrir no navegador.

Se preferir, abra a pasta no VS Code e use a extensão **Live Server**.

## 🧩 Como usar

1. **Cadastrar:** preencha nome, preço, validade e categoria e clique em **Salvar**. O produto aparece na tabela.
2. **Buscar:** digite o nome no campo de busca. A tabela atualiza sozinha.
3. **Filtrar:** escolha uma categoria na lista ao lado da busca.

## 💡 Detalhes do código

- `escapeHTML()` impede que texto digitado pelo usuário seja interpretado como HTML, o que evita problemas de segurança.
- `formatarData()` converte a data sem usar `Date`, para não ter erro de fuso horário.
- `toLocaleString("pt-BR")` formata o preço como moeda brasileira.
- `aplicarBusca()` junta a busca por nome e o filtro de categoria, e atualiza a tabela.

## ⚠️ Limitação

Os produtos ficam guardados **apenas na memória do navegador**. Se você recarregar a página, os produtos cadastrados somem e a tabela volta para os 5 exemplos iniciais.

## 🎓 Atividades que originaram o projeto

| Etapa | O que foi feito |
|-------|-----------------|
| 1 | Página em HTML5 com estrutura semântica e um formulário de cadastro |
| 2 | Estilização com CSS: reset do box model, Flexbox e formulário organizado |
| 3 | JavaScript para mostrar uma mensagem de confirmação ao salvar o produto |

## 🚀 Ideias para melhorar

- Salvar os produtos no `localStorage` para não perderem ao recarregar a página
- Adicionar botões de editar e excluir produto
- Incluir mais categorias
- Deixar a tabela responsiva para celular

## 👨‍💻 Autor

Feito por **Matheus Almeida**.
