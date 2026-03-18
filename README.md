# 👥 Customer Segmentation — K-Means Clustering

<div align="center">

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-K--Means-F7931E?style=flat-square)
![Status](https://img.shields.io/badge/Status-Concluído-00d4ff?style=flat-square)

**Segmentação de clientes com K-Means, avaliação rigorosa e interpretação de negócio.**

</div>

---

## 📋 Sobre o Projeto

Projeto de aprendizado não-supervisionado para identificar grupos naturais de clientes com base em comportamento de compra e perfil demográfico. O foco está na **qualidade dos clusters** e na **tradução dos resultados em ações de negócio**.

---

## 🔬 Metodologia

### 1. Pré-processamento
- Tratamento de nulos e outliers
- Padronização com StandardScaler
- Análise de correlação entre features

### 2. Escolha do K Ideal
| Método | Descrição |
|--------|-----------|
| **Elbow Method** | Identifica ponto de inflexão na inércia |
| **Silhouette Score** | Mede coesão e separação dos clusters |

### 3. Modelagem
- K-Means com K ótimo identificado
- Múltiplas inicializações (k-means++)

### 4. Interpretação de Negócio
Cada cluster recebe um perfil de cliente:
- 🛒 **Cluster A** — Clientes de alto valor / frequência
- 💤 **Cluster B** — Clientes dormentes / baixo engajamento
- 🆕 **Cluster C** — Novos clientes com potencial
- *(varia conforme os dados)*

---

## 📊 Visualizações

- Gráfico Elbow para escolha de K
- Silhouette plot por cluster
- PCA 2D para visualização dos grupos
- Radar chart de perfil por cluster
- Heatmap de características médias

---

## 💡 Aplicações de Negócio

- **Marketing direcionado** por segmento
- **Estratégias de retenção** para clientes dormentes
- **Upsell/cross-sell** para alto valor
- **Onboarding personalizado** para novos clientes

---

## 🛠️ Tecnologias

- **Scikit-Learn** — K-Means, PCA, StandardScaler
- **Pandas / NumPy** — manipulação de dados
- **Matplotlib / Seaborn / Plotly** — visualizações avançadas

---

## 🚀 Como Executar

```bash
git clone https://github.com/henry842/customer-segmentation-kmeans.git
cd customer-segmentation-kmeans
pip install -r requirements.txt
jupyter notebook customer_segmentation.ipynb
```

---

<div align="center">
  <a href="https://github.com/henry842">👤 henry842</a> •
  <a href="https://github.com/henry842?tab=repositories">📂 Outros projetos</a>
</div>
