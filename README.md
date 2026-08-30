# Dio_Excel_Com_IA
Repositorio com os projetos do curso da DIO de Excel com IA

┌────────────────────────────────────────────────────────────────────────┐
│                        CALCULADORA DE INVESTIMENTOS                    │
├───────────────────┬────────────────────────────────┬───────────────────┤
│   CONFIGURAÇÕES   │      INVESTIMENTO MENSAL       │     CENÁRIOS      │
│  Salário & Aporte │    Juros Compostos & Renda     │  2 a 30 Anos      │
└───────────────────┴────────────────────────────────┴───────────────────┘
│
▼
┌────────────────────────────────────────────────────────────────────────┐
│             ALOCAÇÃO ESTRATÉGICA EM FUNDOS IMOBILIÁRIOS (FIIs)         │
│         Papel • Tijolo • Híbridos • FoFs • Desenvolvimento             │
└────────────────────────────────────────────────────────────────────────┘

---

## 🚀 Funcionalidades Principais

### 1. ⚙️ Configurações e Gestão Orçamentária
- **Salário Mensal & Taxa Base:** Definição da renda mensal e taxa esperada de rentabilidade da carteira.
- **Sugestão de Aporte Automatizada:** Aplicação de diretrizes financeiras (ex: aporte de 30% da renda mensal).

### 2. 📈 Simulador de Juros Compostos & Dividendos
- **Cálculo de Aporte Mensal Recorrente:** Projeção personalizada por horizonte de tempo (ex: 10 anos).
- **Patrimônio Acumulado ($VF$):** Cálculo preciso utilizando fluxo de caixa mensal capitalizado.
- **Renda Passiva Mensal:** Estimativa imediata do dividendo mensal gerado pelo patrimônio alcançado.

### 3. ⏳ Matriz de Cenários Multitemporal
Tabela comparativa automática demonstrando o poder dos juros compostos ao longo do tempo:

| Horizonte | Patrimônio Projetado | Dividendo Mensal Estimado |
| :--- | :--- | :--- |
| **2 Anos** | R$ 46.316,19 | R$ 277,90 |
| **5 Anos** | R$ 129.536,52 | R$ 777,22 |
| **10 Anos** | R$ 315.005,42 | R$ 1.890,03 |
| **20 Anos** | R$ 960.772,21 | R$ 5.764,63 |
| **30 Anos** | R$ 2.284.605,80 | R$ 13.707,63 |

> *Valores baseados em aporte de R$ 1.800,00/mês a uma taxa média de 0,60% a.m.*

### 4. 🏢 Alocação Inteligente em FIIs
Divisão do capital mensal entre os principais segmentos de Fundos Imobiliários conforme o perfil de risco selecionado (ex: **Conservador**):

- **FIIs de Papel (CRI / Recebíveis):** 30% *(R$ 540,00)*
- **FIIs de Tijolo (Lajes, Logística, Shoppings):** 50% *(R$ 900,00)*
- **FIIs Híbridos:** 10% *(R$ 180,00)*
- **FoFs (Fundos de Fundos):** 10% *(R$ 180,00)*
- **Desenvolvimento & Hotelaria:** 0%

---

## 🧮 Lógica e Metodologia Financeira

As projeções utilizam as fórmulas padrão da matemática financeira para anuidades postecipadas com aportes mensais constantes:

1. **Valor Futuro ($VF$):**
   $$VF = PMT \\times \\left[ \\frac{(1 + i)^n - 1}{i} \\right]$$
   - $PMT$ = Aporte mensal recorrente
   - $i$ = Taxa de juros mensal (ex: $0{,}60\\% = 0{,}006$)
   - $n$ = Número total de períodos (meses)

2. **Renda Passiva Mensal (Dividendos):**
   $$\\text{Dividendo} = VF \\times i$$

3. **Alocação por Segmento:**
   $$\\text{Valor do Aporte} = \\text{Aporte Total} \\times \\% \\text{ do Segmento}$$

---
