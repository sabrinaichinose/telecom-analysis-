# Análise ConnectaTel

## Objetivo do projeto 🎯

Analisar o comportamento dos clientes da **ConnectaTel**, uma empresa de telecomunicações, para:
- identificar e tratar problemas de qualidade dos dados (valores ausentes, sentinels, datas impossíveis);
- entender o perfil de uso (mensagens, chamadas e minutos) e detectar outliers;
- segmentar os clientes por nível de uso e por faixa etária;
- gerar recomendações para o negócio.

## Datasets utilizados 📊
Os dados são lidos direto de links públicos do curso.
| Arquivo | Conteúdo |
|---|---|
| `plans.csv` | Catálogo de planos: preço, minutos, mensagens e GB incluídos, custo por extra |
| `users_brasil.csv` | Clientes: idade, cidade, data de cadastro, plano e data de churn |
| `usage.csv` | Registros de uso: chamadas (com duração) e mensagens (com tamanho) |

## Etapas da análise 🧭
1. **Carga e exploração** dos três datasets (`info`, `head`, valores ausentes).
2. **Diagnóstico de qualidade:** sentinels (`-999` em `age`, `"?"` em `city`), ausentes e datas fora do período (cadastros em 2026).
3. **Limpeza:**
   - `-999` trocado por ausente e preenchido com a mediana da idade;
   - `"?"` tratado como ausente;
   - datas impossíveis convertidas em ausentes.
4. **Verificação MAR** em `usage`: `duration` só existe para chamadas e `length` só para mensagens.
5. **Perfil por usuário:** mensagens, chamadas e minutos de chamada, combinados com os dados dos clientes.
6. **Estatísticas e gráficos:** `describe()`, histogramas, boxplots e contagens por categoria.
7. **Outliers pelo método IQR**, com decisão KEEP / DROP / CAP para cada variável.
8. **Segmentação** com `if/elif/else` e `apply`:
   - uso: `Baixo uso`, `Uso médio`, `Alto uso`;
   - idade: `Jovem`, `Adulto`, `Idoso`.
9. **Análise executiva** com problemas encontrados, segmentos e recomendações.

## Como executar o notebook ▶️
1. Abra o arquivo `sabrinaichinose/ telecom-analysis-` aqui no GitHub para visualizar o notebook 
2. Para executar, clone ou baixe este repositório (**Code → Download ZIP**).
3. Instale as bibliotecas: `pip install pandas numpy seaborn matplotlib jupyter`.
4. Rode `jupyter notebook` e abra o arquivo `.ipynb`.

## Guia rápido de reprodução 🔁
1. Abra o notebook no Jupyter.
2. Execute as células em ordem (`Kernel → Restart & Run All`).
3. Confira as saídas.
4. Se algo divergir, rode novamente desde a primeira célula, pois algumas células dependem das anteriores.
