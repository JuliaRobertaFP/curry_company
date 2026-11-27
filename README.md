# Curry Company | Dashboard de Crescimento de Delivery

Dashboard interativo em **Python + Streamlit** para acompanhar os indicadores de crescimento de um marketplace de entrega de comida, nos moldes de um aplicativo de delivery. A análise está organizada em três frentes: **empresa**, **entregadores** e **restaurantes**.

🔗 **[Acessar o dashboard online](https://currycompany-home-ftc.streamlit.app/)**
*(Se o app estiver inativo, clique em "Yes, get this app back up!" e aguarde cerca de 1 minuto.)*

![Visão Empresa](images/visao-empresa.png)

---

## Contexto

A Curry Company é uma empresa fictícia, usada como estudo de caso. Ela conecta restaurantes, entregadores e clientes. O objetivo foi construir uma ferramenta que reunisse, em um só lugar, as principais métricas do negócio para apoiar o acompanhamento do crescimento e a tomada de decisão.

Projeto desenvolvido em um curso da **Comunidade DS**.

## Base de dados

Base de pedidos de delivery disponibilizada no curso, com cerca de 45 mil registros, de fevereiro a abril de 2022. Contém informações de pedidos, entregadores (idade, avaliação, condição do veículo), restaurantes, clima, densidade de trânsito, tipo de cidade e tempo de entrega.

## Ferramentas

| Ferramenta | Uso no projeto |
|---|---|
| Python (Jupyter Notebook) | Limpeza, tratamento e análise exploratória |
| Pandas | Manipulação e agregação dos dados |
| Plotly | Gráficos interativos |
| Folium | Mapa de localização das entregas |
| Haversine | Cálculo da distância entre restaurante e local de entrega |
| Streamlit | Construção e publicação do dashboard |

## Tratamento dos dados

Antes da análise, os dados passaram por uma etapa de limpeza:

- remoção de registros com valores ausentes (`NaN`);
- conversão de tipos (texto para número inteiro, decimal e data);
- remoção de espaços extras em campos de texto;
- extração do valor numérico da coluna de tempo de entrega.

## Estrutura do dashboard

### 1. Visão Empresa
- **Gerencial:** pedidos por dia, distribuição dos pedidos por densidade de trânsito e volume por cidade e tipo de trânsito.
- **Tática:** pedidos por semana e média semanal de pedidos por entregador.
- **Geográfica:** mapa com a localização central das entregas por cidade e tipo de trânsito.

![Visão Empresa – Tática](images/visao-empresa-tatica.png)

### 2. Visão Entregadores
- Idade máxima e mínima dos entregadores, além da melhor e da pior condição de veículo.
- Avaliação média por entregador, por condição de trânsito e por clima.
- Ranking dos entregadores mais rápidos e mais lentos por cidade.

![Visão Entregadores](images/visao-entregadores.png)

### 3. Visão Restaurantes
- Quantidade de entregadores únicos e distância média entre restaurante e cliente.
- Tempo médio e desvio padrão de entrega, com e sem festival.
- Distância média por cidade, tempo médio por tipo de pedido e por combinação de cidade e trânsito.

![Visão Restaurantes](images/visao-restaurantes.png)

Todas as páginas têm filtros de **data limite** e **condição de trânsito** na barra lateral.

## Como executar localmente

```bash
git clone https://github.com/JuliaRobertaFP/curry_company.git
cd curry_company
pip install -r requirements.txt
streamlit run Home.py
```

## Estrutura do repositório

```
curry_company/
├── Home.py                      # Página inicial do dashboard
├── pages/
│   ├── 1_VisaoEmpresa.py
│   ├── 2_VisaoEntregadores.py
│   └── 3_VisaoRestaurantes.py
├── images/                      # Capturas de tela do dashboard
├── train_ftc.csv                # Base de dados
├── logo1.png
└── requirements.txt
```

## Competências aplicadas

Limpeza e tratamento de dados · Análise exploratória · Construção de KPIs · Visualização de dados · Publicação de dashboard

---

**Júlia Roberta** · [LinkedIn](https://www.linkedin.com/in/j%C3%BAlia-roberta-618a43257) · juuliapaulini@gmail.com
