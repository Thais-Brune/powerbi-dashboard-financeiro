# powerbi-dashboard-financeiro

Este projeto foi desenvolvido utilizando Power BI com base na sample Financials disponibilizada no repositório oficial do curso.

O objetivo foi construir um relatório financeiro mais elaborado, contendo múltiplas páginas, navegação interativa, segmentadores, indicadores e diferentes visuais para análise de dados financeiros e comerciais.

O projeto também explora recursos de usabilidade e experiência do usuário, utilizando botões de navegação, imagens, indicadores dinâmicos e alternância entre visuais.

Dados utilizados no projeto:

Repositório Power BI Analyst

Objetivos do Projeto
Objetivo Geral

Desenvolver um dashboard financeiro interativo no Power BI utilizando recursos avançados de navegação e visualização de dados.

## Objetivos Específicos
Criar um relatório com múltiplas páginas;
Utilizar segmentadores de dados;
Configurar botões de navegação;
Implementar indicadores financeiros;
Criar gráficos dinâmicos;
Trabalhar com navegação interativa;
Publicar o relatório no Power BI Service.
Tecnologias Utilizadas
Power BI Desktop
Power Query
DAX
Power BI Service
GitHub

Desenvolvimento do Projeto
1. Importação da Base de Dados

A base financials foi importada no Power BI Desktop.

Etapas realizadas
Abrir o Power BI;
Selecionar:
Obter Dados → Excel;
Importar o arquivo:
financials.xlsx;
Aplicar tratamento no Power Query.

2. Tratamento dos Dados

Foram realizados ajustes nos dados:

Alteração de tipos de dados;
Renomeação de colunas;
Tratamento de valores nulos;
Organização das categorias.

3. Estrutura do Relatório

O relatório foi dividido em duas páginas principais.

Página 1 - Visão Geral Financeira
Elementos criados
Indicadores financeiros;
Gráficos de vendas;
Gráfico de lucro;
Segmentadores;
Botões de navegação;
Cards com KPIs.
Indicadores Utilizados
Total de Vendas
Total Sales = SUM(financials[Sales])
Total de Lucro
Total Profit = SUM(financials[Profit])
Total de Unidades Vendidas
Units Sold = SUM(financials[Units Sold])
Margem de Lucro
Profit Margin = 
DIVIDE(
    SUM(financials[Profit]),
    SUM(financials[Sales]),
    0
)

Visuais Utilizados
Gráfico de Barras
Objetivo

Comparar vendas por país.

Gráfico de Linha
Objetivo

Analisar evolução temporal das vendas.

Cartões KPI
Objetivo

Exibir métricas principais do relatório.

Segmentadores de Dados

Foram utilizados segmentadores para permitir filtragem dinâmica.

Segmentadores utilizados
Ano;
Produto;
Segmento;
País.
Botões de Navegação

Os botões foram configurados para permitir navegação entre páginas do relatório.

Funcionalidades
Ir para Página 1;
Ir para Página 2;
Voltar ao menu principal;
Alternar visuais.
Botões com Imagem

Foram utilizados ícones personalizados para melhorar a experiência visual.

Exemplos
Botão Home;
Botão Próximo;
Botão Voltar;
Botão Filtro.
Alternância de Visuais

Foi implementada troca de visuais utilizando:

Indicadores;
Botões;
Painel de seleção;
Marcadores (Bookmarks).
Página 2 - Análises Detalhadas
Conteúdo
Comparativo entre segmentos;
Análise de lucro por produto;
Distribuição geográfica;
Análise temporal avançada.
Recursos Interativos Aplicados
Tooltips personalizados;
Destaque cruzado entre gráficos;
Filtros dinâmicos;
Navegação entre páginas;
Interação entre visuais.
Publicação no Power BI Service

Após conclusão do relatório, o dashboard foi publicado no Power BI Service para compartilhamento online.

Boas Práticas Aplicadas
Layout organizado;
Padronização visual;
Uso moderado de cores;
Navegação intuitiva;
Títulos claros;
Segmentadores bem posicionados.
Aprendizados Obtidos

Durante o desenvolvimento deste projeto foi possível aprender:

Construção de dashboards interativos;
Criação de medidas DAX;
Utilização de bookmarks;
Configuração de botões;
Navegação entre páginas;
Publicação no Power BI Service;
Boas práticas de visualização de dados.
Capturas de Tela

Conclusão

O projeto permitiu desenvolver um relatório financeiro interativo no Power BI utilizando recursos avançados de navegação, filtros e visualização de dados.

Além da criação dos dashboards, foram aplicadas boas práticas de usabilidade e organização visual, proporcionando uma experiência mais intuitiva e dinâmica ao usuário.
