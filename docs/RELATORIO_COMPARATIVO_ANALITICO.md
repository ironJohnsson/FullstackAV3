# Relatório Comparativo Analítico e Metodológico — Vulnerabilidade Socioenergética em Salvador/BA

**Instituição:** Centro Universitário SENAI CIMATEC  
**Curso:** Graduação em Desenvolvimento de Sistemas | **Unidade Curricular:** Desenvolvimento Fullstack  
**Professor:** Celso Barreto | **Avaliação:** AV3 — Parcial (Situação de Aprendizagem / Projeto Integrador Fullstack)  
**Recorte Territorial Principal:** **Beiru / Tancredo Neves** (`CD_BAIRRO = 2927408018`) e **Pernambués** (`CD_BAIRRO = 2927408117`), contextualizados em **Salvador/BA** (`CD_MUN = 2927408`) e no **Estado da Bahia** (`CD_UF = 29`).

---

## 1. Introdução e Escopo Metodológico

Este relatório consolida a análise empírica e multiescalar do **Observatório de Vulnerabilidade Socioenergética de Salvador**, integrando microdados e agregados oficiais de três instituições nacionais:

1. **IBGE — Censo Demográfico 2022:** Agregados por Bairro, Município e Setores Censitários (Básico, Características dos Domicílios Particulares Permanentes Ocupados — DPPO 1 a 3, Demografia, Alfabetização, Cor ou Raça, Rendimento do Responsável, Características Urbanísticas do Entorno dos Domicílios e Malha Territorial Digital `CD2022`).
2. **IPEA — Atlas da Vulnerabilidade Social (IVS):** Índice de Vulnerabilidade Social Geral e suas três dimensões (*Infraestrutura Urbana*, *Capital Humano* e *Renda e Trabalho*) nas escalas efetivamente publicadas pelo IPEA (Unidade da Federação — Bahia, Município/RM — Salvador e Unidades de Desenvolvimento Humano — UDHs intramunicipais).
3. **EPE — Anuário Estatístico de Energia Elétrica (Série Histórica 2018–2025):** Consumo residencial de energia elétrica (GWh) e número de unidades consumidoras residenciais no Estado da Bahia (`UF = BA`), desagregados entre **Subclasse Residencial Convencional** e **Subclasse Residencial Baixa Renda (Tarifa Social de Energia Elétrica — TSEE)**.

### Rigor Multiescalar e Classificação de Indicadores
Em conformidade estrita com as boas práticas de engenharia e ciência de dados territoriais:
- **Nenhum indicador estadual ou municipal foi replicado artificialmente como se fosse dado nativo de bairro.**
- Todos os **24 indicadores** catalogados no banco relacional (`supabase/schema.sql`) e nos arquivos processados (`data/processed/indicadores.json`) recebem classificação explícita entre:
  - **`Dado observado`**: Variável primária divulgada diretamente pelo órgão oficial na respectiva escala geográfica (`bairro`, `setor_censitario`, `municipio`, `uf` ou `udh`).
  - **`Indicador derivado`**: Razão, proporção, densidade ou taxa calculada matematicamente a partir de duas ou mais variáveis primárias oficiais da mesma fonte e escala.
  - **`Proxy/estimativa`**: Indicador sintético exploratório ou variável contextual de recorte superior utilizada com justificativa metodológica explícita.

---

## 2. Nota Técnica Geográfica: Equivalência "Beiru / Tancredo Neves" e Dualidade Bairro Oficial vs. Favela e Comunidade Urbana (FCU)

Uma descoberta técnica fundamental durante a investigação da base territorial do **Censo Demográfico 2022 do IBGE** (`Agregados por Bairros` e `Malha de Setores Censitários BA_setores_CD2022`) refere-se à denominação oficial e à sobreposição morfológica dos territórios estudados:

1. **Denominação Oficial na Malha de Bairros (`CD_BAIRRO = 2927408018`):**  
   Na tabela oficial do IBGE Censo 2022 (alinhada à Lei Municipal nº 9.278/2017 de delimitação dos 163 bairros de Salvador), o território é registrado exatamente como **`Beiru / Tancredo Neves`**, reconhecendo tanto o nome histórico de resistência negra e quilombola (*Beiru*, em homenagem a Gbeiru) quanto a denominação administrativa adotada a partir da década de 1980 (*Tancredo Neves*).
2. **Dualidade Recorte de Bairro vs. Favela e Comunidade Urbana (FCU):**  
   O Censo 2022 divulga dois recortes espaciais distintos que não devem ser confundidos sem explicitação metodológica:
   - **Como Bairro Oficial (`CD_BAIRRO`):**
     - **Beiru / Tancredo Neves (`2927408018`):** `38.329` moradores em `1,6362 km²` (`72` setores censitários).
     - **Pernambués (`2927408117`):** `52.564` moradores em `3,2074 km²` (`100` setores censitários).
   - **Como Favela e Comunidade Urbana (`CD_FCU`, antigo Aglomerado Subnormal):**
     - **FCU Beiru / Tancredo Neves (`29274080237`):** `38.871` moradores — **1ª maior Favela e Comunidade Urbana da Bahia e 10ª maior do Brasil** no Censo 2022 (cujo polígono de setores censitários de FCU extrapola levemente a divisa administrativa do bairro).
     - **FCU Pernambués (`29274080129`):** `35.110` moradores — **2ª maior Favela e Comunidade Urbana da Bahia e 11ª maior do Brasil** (correspondendo a `66,8%` da população total do bairro Pernambués).

---

## 3. Síntese Comparativa de Indicadores Observados e Derivados (Censo 2022)

A tabela a seguir confronta os indicadores oficiais do Censo Demográfico 2022 para **Beiru / Tancredo Neves**, **Pernambués** e a média municipal de **Salvador**:

| Código | Indicador | Classificação | Beiru / Tancredo Neves | Pernambués | Salvador (Município) | Leitura Analítica |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| `POP_RESIDENTE` | População residente total (`V0001`) | `Dado observado` | **38.329 hab** | **52.564 hab** | 2.417.678 hab | Pernambués tem +37,1% mais moradores absolutos |
| `AREA_KM2` | Área territorial oficial (`AREA_KM2`) | `Dado observado` | **1,6362 km²** | **3,2074 km²** | 693,4421 km² | Beiru tem metade da área territorial de Pernambués |
| `DENSIDADE_DEMOGRAFICA` | Densidade demográfica (`hab/km²`) | `Indicador derivado` | **23.425,5 hab/km²** | **16.388,4 hab/km²** | 3.486,5 hab/km² | Beiru é **42,9% mais denso** que Pernambués e 6,7x Salvador |
| `DOM_TOTAIS` | Total de domicílios recenseados (`V0002`) | `Dado observado` | **19.870 dom** | **27.278 dom** | 1.212.383 dom | Alta concentração habitacional em ambos os bairros |
| `DOM_OCUPADOS` | Domicílios Particulares Permanentes Ocupados (`V00001`) | `Dado observado` | **15.454 DPPO** | **21.561 DPPO** | 958.539 DPPO | Base domiciliar efetiva para infraestrutura e energia |
| `MEDIA_MORADORES_DOM` | Média de moradores por DPPO (`V0005`) | `Dado observado` | **2,50 mor/dom** | **2,40 mor/dom** | 2,50 mor/dom | Maior média intradomiciliar em Beiru frente a Pernambués |
| `RENDA_MEDIA_RESP` | Rendimento médio mensal do responsável (`V06004`) | `Dado observado` | **R$ 2.035,87** | **R$ 2.316,25** | R$ 3.160,73 | Beiru tem renda média **12,1% menor** que Pernambués e **35,6% menor** que Salvador |
| `RENDA_MEDIANA_RESP` | Mediana do rendimento do responsável (`V06006`) | `Dado observado` | **R$ 1.212,00** | **R$ 1.212,00** | R$ 1.230,00 | Metade dos responsáveis recebe até 1 Salário Mínimo (2022) |
| `PERC_SETORES_BAIXA_RENDA` | % de setores com renda média ≤ 1,5 SM (`R$ 1.818`) | `Indicador derivado` | **85,92%** (61/71 válidos) | **72,00%** (72/100) | 57,33% | Vulnerabilidade de renda generalizada em Beiru; desigualdade interna em Pernambués |
| `TAXA_ALFABETIZACAO_15MAIS` | Taxa de alfabetização (15 anos ou mais) | `Indicador derivado` | **95,04%** | **96,76%** | 96,63% | Hiato educacional de -1,72 p.p. em Beiru frente a Pernambués |
| `PERC_POP_NEGRA` | População negra (pretos + pardos) | `Indicador derivado` | **91,50%** | **86,61%** | 83,28% | Forte marcador de desigualdade sociorracial territorial |
| `PERC_POP_0_14` | Proporção de crianças e adolescentes (0–14 anos) | `Indicador derivado` | **18,01%** | **15,81%** | 16,80% | Maior pressão demográfica jovem em Beiru |
| `PERC_POP_60_MAIS` | Proporção de pessoas idosas (60 anos ou mais) | `Indicador derivado` | **14,99%** | **15,04%** | 16,53% | Menor participação relativa de idosos nas periferias densas |
| `ACESSO_AGUA_REDE` | Domicílios ligados à rede geral de água | `Indicador derivado` | **99,82%** | **99,74%** | 99,13% | Cobertura quase universal da rede física de abastecimento |
| `ESGOTO_REDE_ADEQUADO` | Esgotamento sanitário via rede geral ou fossa ligada | `Indicador derivado` | **98,16%** | **98,76%** | 94,86% | Alta conexão física; déficit residual persiste em fundos de vale |
| `COLETA_LIXO_DIRETA` | Coleta **direta** de lixo (porta a porta) | `Indicador derivado` | **29,19%** | **40,83%** | 57,26% | **Gargalo crítico:** 68,14% em Beiru e 54,61% em Pernambués dependem de caçamba; **4,56%** (~983 DPPO) em Pernambués sem coleta |
| `ENTORNO_ILUMINACAO_PUBLICA` | Domicílios em vias com iluminação pública | `Indicador derivado` | **96,51%** | **98,51%** | 98,22% | **528 domicílios em Beiru** (entorno) e **320 em Pernambués** em becos/escadarias sem iluminação |
| `ENTORNO_PAVIMENTACAO` | Domicílios em vias pavimentadas | `Indicador derivado` | **98,21%** | **98,65%** | 97,87% | Cobertura viária principal elevada (inclui escadarias cimentadas) |
| `ENTORNO_CALCADA` | Domicílios em vias com calçada/passeio | `Indicador derivado` | **39,46%** | **38,57%** | 56,87% | Mais de **60% dos domicílios sem calçada** em ambos os bairros |
| `ENTORNO_ARBORIZACAO` | Domicílios em faces de quadra arborizadas | `Indicador derivado` | **24,48%** | **34,02%** | 34,51% | **Risco térmico (proxy):** 74,37% dos domicílios em Beiru e 65,07% em Pernambués em vias **sem nenhuma árvore** |
| `ENTORNO_RAMPA_CADEIRANTE` | Domicílios em vias com rampa para cadeirante | `Indicador derivado` | **0,73%** | **7,12%** | 7,15% | Exclusão quase total de mobilidade acessível em Beiru |
| `IEVS_EXPLORATORIO` | **Índice Exploratório de Vulnerabilidade Socioenergética** | `Proxy/estimativa` | **66,17 / 100** | **52,98 / 100** | 40,19 / 100 | Beiru apresenta vulnerabilidade socioenergética **+13,19 pts (+24,9%) superior** a Pernambués |

---

## 4. Respostas Fundamentadas ao Desafio Analítico Obrigatório (8 Questões — Seção 9)

> As perguntas abaixo reproduzem literalmente a Seção 9 da Situação de Aprendizagem. As mesmas respostas estão persistidas na tabela `analyses` do Supabase e são exibidas na Tela 5 do dashboard. Em cada resposta, a classificação do indicador (`Dado observado`, `Indicador derivado` ou `Proxy/estimativa`) e a escala geográfica da fonte são explicitadas.

### Questão 1 — Qual é o perfil demográfico de Beiru/Tancredo Neves e Pernambués?

| Indicador (IBGE, Censo 2022) | Classificação | Beiru / Tancredo Neves | Pernambués | Salvador |
| :--- | :---: | :---: | :---: | :---: |
| População residente | `Dado observado` | 38.329 hab | 52.564 hab | 2.417.678 hab |
| Área | `Dado observado` | 1,6362 km² | 3,2074 km² | 693,4421 km² |
| Densidade demográfica | `Indicador derivado` | 23.425,5 hab/km² | 16.388,4 hab/km² | 3.486,5 hab/km² |
| Domicílios totais / ocupados (DPPO) | `Dado observado` | 19.870 / 15.454 | 27.278 / 21.561 | 1.212.383 / 958.539 |
| Moradores por DPPO | `Dado observado` | 2,50 | 2,40 | 2,50 |
| População de 0 a 14 anos | `Indicador derivado` | 18,01% | 15,81% | 16,80% |
| População de 60 anos ou mais | `Indicador derivado` | 14,99% | 15,04% | 16,53% |
| População negra (pretos + pardos) | `Indicador derivado` | 91,50% | 86,61% | 83,28% |

**Leitura:** Pernambués tem mais moradores em termos absolutos (+37,1%), mas Beiru / Tancredo Neves concentra sua população em metade da área, chegando a uma densidade 42,9% maior que a de Pernambués e 6,7 vezes a de Salvador. Beiru tem estrutura etária mais jovem (18,01% de 0 a 14 anos; razão de dependência de 49,24% contra 44,61% em Pernambués) e maior proporção de população negra (91,50%, sendo 41,65% de pretos).

**Cuidado geográfico:** o recorte de bairro oficial (`CD_BAIRRO`) não coincide com o recorte de Favela e Comunidade Urbana (FCU) do mesmo Censo: a FCU Beiru / Tancredo Neves soma 38.871 moradores e a FCU Pernambués, 35.110 (ver Seção 2). Este relatório usa sempre o recorte de bairro, salvo indicação em contrário.

---

### Questão 2 — Como se distribuem os indicadores de rendimento?

- **Média x mediana:** o rendimento mediano do responsável pelo domicílio (`V06006`, `Dado observado`) é o mesmo nos dois bairros, **R$ 1.212,00** (1 salário mínimo de 2022): metade dos responsáveis recebe até 1 SM. Já o rendimento médio (`V06004`) é de **R$ 2.035,87** no Beiru (35,6% abaixo de Salvador, R$ 3.160,73) e **R$ 2.316,25** em Pernambués (13,8% acima do Beiru e 26,7% abaixo de Salvador).
- **Concentração de baixa renda por setor censitário (`Indicador derivado`):** **85,92%** dos setores válidos do Beiru (61 de 71) têm rendimento médio do responsável ≤ 1,5 SM (R$ 1.818), contra **72,00%** em Pernambués (72 de 100) e 57,33% em Salvador.
- **Desigualdade interna:** a razão média/mediana é de **1,91** em Pernambués e **1,68** no Beiru. Pernambués combina 72 setores de baixa renda com 6 setores de rendimento médio acima de R$ 4.500, o que eleva sua média; no Beiru a baixa renda é mais homogênea.

**Limitação:** a concentração por setor é uma medida ecológica. Famílias de baixa renda também vivem em setores de média mais alta, e o rendimento do responsável não equivale à renda domiciliar per capita.

---

### Questão 3 — Quais condições habitacionais podem representar vulnerabilidade?

O acesso físico às redes é quase universal: água por rede geral em **99,82%** (Beiru) e **99,74%** (Pernambués) dos domicílios, e esgoto por rede geral ou fossa ligada à rede em **98,16%** e **98,76%**. As condições que podem representar vulnerabilidade estão em outros pontos (todos `Indicador derivado`, IBGE, escala de bairro):

1. **Coleta de lixo:** só **29,19%** dos domicílios do Beiru e **40,83%** de Pernambués têm coleta direta porta a porta (Salvador: 57,26%). A maioria depende de caçamba (68,14% e 54,61%). Em Pernambués, **4,56%** (cerca de 983 domicílios) não têm coleta regular.
2. **Saneamento precário residual:** 230 domicílios no Beiru (1,49%) e 135 em Pernambués (0,63%) usam fossa rudimentar, vala ou destino semelhante.
3. **Adensamento domiciliar:** 206 domicílios no Beiru (1,33%) e 202 em Pernambués (0,94%) têm 6 ou mais moradores, o que tende a aumentar a demanda por refrigeração de alimentos, banho e iluminação.
4. **Tipologia:** casas são 89,6% dos domicílios no Beiru, 77,9% em Pernambués e 69,4% em Salvador.

**Limitação:** o Censo 2022 não informa material de cobertura, forro ou isolamento térmico. O desempenho térmico das moradias continua sendo uma hipótese a verificar em campo.

---

### Questão 4 — Quais diferenças existem na infraestrutura urbana?

| Característica do entorno (IBGE, Censo 2022) | Beiru / Tancredo Neves | Pernambués | Salvador |
| :--- | :---: | :---: | :---: |
| Domicílios em vias com iluminação pública | 96,51% (528 sem) | 98,51% (320 sem) | 98,22% |
| Vias pavimentadas | 98,21% | 98,65% | 97,87% |
| Vias com calçada | 39,46% | 38,57% | 56,87% |
| Faces de quadra com arborização | 24,48% | 34,02% | 34,51% |
| Rampa para cadeirante | 0,73% | 7,12% | 7,15% |
| Bueiro / boca de lobo | 60,92% | 68,88% | 55,59% |

**Leitura:** a pavimentação é alta nos dois bairros (inclui escadarias cimentadas). As diferenças mais fortes estão na **arborização** (74,37% dos domicílios do Beiru em faces sem nenhuma árvore, contra 65,07% em Pernambués), na **acessibilidade** (rampas quase inexistentes no Beiru) e na **iluminação pública**, um pouco menor no Beiru. A falta de calçada atinge mais de 60% dos domicílios nos dois bairros, bem acima de Salvador.

**Limitação:** iluminação pública descreve o entorno do domicílio. Ela não mede a continuidade nem a qualidade do fornecimento de energia dentro de casa. A relação entre relevo/ocupação e a falta de rampas é uma hipótese que o Censo não permite confirmar.

---

### Questão 5 — Quais indicadores permitem discutir riscos de vulnerabilidade energética?

Nenhum indicador disponível mede diretamente a vulnerabilidade energética das famílias. Os indicadores abaixo permitem **discutir riscos** e foram sintetizados no IEVS exploratório (Seção 5):

| Risco discutido | Indicadores usados | Classificação | Por que é só um risco |
| :--- | :--- | :---: | :--- |
| Sensibilidade do orçamento ao custo da energia | Mediana de R$ 1.212; 85,92% (Beiru) e 72,00% (Pernambués) dos setores com renda ≤ 1,5 SM | `Dado observado` / `Indicador derivado` | Baixa renda não comprova pobreza energética da família |
| Peso estimado da conta na renda | `PROXY_COMPROMETIMENTO_RENDA_ENERGIA`: 7,76% (Beiru), 6,75% (Pernambués), 5,90% (Salvador) | `Proxy/estimativa` | Usa tarifa e consumo típicos, não contas reais |
| Desconforto térmico e demanda por ventilação | Arborização (24,48% x 34,02%), densidade; `PROXY_RISCO_TERMICO_URBANO` = 82,10 x 65,26 | `Proxy/estimativa` | Não há medição de temperatura nas moradias |
| Pressão de demanda domiciliar | Moradores por domicílio; domicílios com 6+ moradores | `Dado observado` | Não informa equipamentos nem consumo |
| Barreira de acesso a cadastros (TSEE/CadÚnico) | Analfabetismo 15+: 4,96% (Beiru) e 3,24% (Pernambués), 2.993 adultos | `Indicador derivado` | Associação plausível, não testada |

---

### Questão 6 — Como os dados energéticos da Bahia contextualizam os territórios?

Os dados da EPE são publicados **apenas na escala estadual (UF = BA)** e foram armazenados com `territorio_id` da Bahia. **Não foram atribuídos aos bairros.**

| Ano | Consumo residencial BA (GWh) | Consumo Baixa Renda BA (GWh) | Consumidores residenciais BA | Consumidores Baixa Renda BA | Participação Baixa Renda |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 2018 | 7.039,93 | 1.219,57 | 5.254.544 | 1.069.207 | 20,35% |
| 2019 | 7.341,87 | 1.431,47 | 5.340.263 | 1.042.195 | 19,52% |
| 2020 | 7.463,54 | 1.665,47 | 5.450.133 | 1.431.456 | 26,26% |
| 2021 | 7.632,08 | 1.836,15 | 5.580.048 | 1.573.528 | 28,20% |
| **2022 (ano do Censo)** | **7.555,35** | **2.102,72** | **5.719.188** | **1.613.851** | **28,22%** |
| 2023 | 7.939,19 | 2.289,92 | 5.863.141 | 1.854.321 | 31,63% |
| 2024 | 8.162,02 | 2.340,95 | 6.008.901 | 1.769.304 | 29,44% |
| 2025 | 8.048,81 | 2.427,58 | 6.162.914 | 2.020.262 | 32,78% |

**Leitura:** entre 2018 e 2025, os consumidores da subclasse Residencial Baixa Renda (Tarifa Social) na Bahia passaram de 1,07 milhão para 2,02 milhões (+88,95%), chegando a cerca de um terço das unidades residenciais. Em 2022, o consumo médio dessa subclasse (108,58 kWh/mês por unidade) era muito próximo ao da classe convencional (110,68 kWh/mês).

**Articulação com os bairros (apenas contextual):** como a mediana do rendimento do responsável é de 1 SM nos dois bairros, é plausível que uma parcela grande dos domicílios seja elegível à Tarifa Social. Isso **não pode ser confirmado** com EPE ou Censo: exigiria dados do CadÚnico e da distribuidora por área. O IVS do IPEA também foi usado só nas escalas publicadas (UF e município em 2022; UDHs no ciclo de 2010: 0,442 para Tancredo Neves/Beiru e 0,398 para Pernambués/Saramandaia).

---

### Questão 7 — Que informações adicionais seriam necessárias para medir vulnerabilidade energética familiar diretamente?

1. **Dados da distribuidora (Neoenergia Coelba) por conjunto elétrico, alimentador ou CEP:** continuidade (DEC e FEC), nível de tensão e perdas não técnicas.
2. **Dados comerciais anonimizados por bairro:** domicílios que de fato recebem a Tarifa Social frente aos elegíveis no CadÚnico, inadimplência e cortes por falta de pagamento.
3. **Pesquisa domiciliar de posse e hábitos de uso:** idade e eficiência (selo Procel) de geladeiras e ventiladores/ar-condicionado, uso de GLP, lenha ou carvão para cozinhar, e gasto com energia como parcela da renda real da família.
4. **Avaliação térmica e construtiva das moradias:** temperatura interna de dia e à noite, tipo de telhado (por exemplo, fibrocimento sem forro) e ventilação cruzada.
5. **Instalações elétricas internas:** estado da fiação e do padrão de entrada, ligações compartilhadas ou irregulares.

---

### Questão 8 — Que intervenções poderiam ser priorizadas, considerando evidências e limitações?

| Prioridade | Intervenção | Onde focar | Evidência | Limitação a considerar |
| :---: | :--- | :--- | :--- | :--- |
| 1 | Busca ativa no CadÚnico / Tarifa Social e eficiência energética (troca de geladeiras antigas e lâmpadas por LED via programas da ANEEL/distribuidora) | 61 setores de baixa renda do Beiru e 72 de Pernambués | Mediana de 1 SM; concentração de setores ≤ 1,5 SM; expansão da Baixa Renda na Bahia | Elegibilidade real precisa ser confirmada no CadÚnico |
| 2 | Arborização com espécies compatíveis com a rede elétrica, telhados frios e sombreamento | Beiru (74,37% sem árvores, maior densidade) | Arborização, densidade, proxy de risco térmico | Efeito sobre temperatura interna e consumo não foi medido |
| 3 | Coleta porta a porta com veículos leves e eliminação de pontos de descarte | Beiru (29,19% de coleta direta) e Pernambués (983 domicílios sem coleta) | Indicadores de coleta do Censo | Relação com energia é indireta (saúde, drenagem, entorno) |
| 4 | Calçadas, rampas e iluminação em becos e escadarias | 528 domicílios sem iluminação no Beiru e 320 em Pernambués; rampas no Beiru | Indicadores de entorno | Iluminação pública não mede qualidade do fornecimento residencial |
| 5 | Geração solar em equipamentos públicos com benefício às famílias | Escolas, postos de saúde e sedes comunitárias dos dois bairros | Densidade alta dificulta solar individual | Depende de regulação (Lei nº 14.300/2022) e de estudo técnico |

Em Pernambués, as ações devem usar o mapa de setores censitários para não deixar que a média do bairro, elevada por poucos setores de renda mais alta, esconda os 72 setores de baixa renda.

---

## 5. Desafio Adicional: Índice Exploratório de Vulnerabilidade Socioenergética (IEVS)

### 5.1. Formulação Matemática e Transparência Metodológica
Em atendimento ao Desafio Adicional da Seção 9 da Situação de Aprendizagem, foi desenvolvido e implementado tanto no pipeline ETL (`etl/run_etl.py`) quanto no simulador interativo do frontend (`src/components/TelaEnergiaIEVS.jsx`) o **Índice Exploratório de Vulnerabilidade Socioenergética (IEVS)**.

- **Classificação:** `Proxy/estimativa` (índice sintético exploratório de caráter pedagógico e analítico; não substitui índices oficiais do IBGE, IPEA ou EPE).
- **Escala:** `0 a 100 pontos` (quanto maior a pontuação, maior a vulnerabilidade socioenergética acumulada).
- **Fórmula Geral:**
  $$\text{IEVS}_i = w_R \cdot I_{\text{Renda},i} + w_H \cdot I_{\text{Hab},i} + w_U \cdot I_{\text{Urb},i}$$
  com pesos base $w_R = 0{,}40$ (**Renda**), $w_H = 0{,}30$ (**Habitação & Saneamento**), $w_U = 0{,}30$ (**Entorno Urbano & Térmico**) ($\sum w = 1{,}00$).

### 5.2. Decomposição por Subdimensão Auditável
| Subdimensão | Peso Padrão | Variáveis Oficiais Componentes (Censo 2022) | Score Beiru / Tancredo Neves | Score Pernambués | Score Salvador |
| :--- | :---: | :--- | :---: | :---: | :---: |
| **1. Renda & Setores Baixa Renda ($I_{\text{Renda}}$)** | **40%** | Déficit de renda média vs. R$ 3.500 (`55%`) + % de setores censitários ≤ 1,5 SM (`45%`) | **73,67** | **60,71** | 33,91 |
| **2. Habitação & Saneamento ($I_{\text{Hab}}$)** | **30%** | Déficit coleta direta (`50%`) + Esgoto precário escalonado (`25%`) + Adensamento 6+ moradores (`25%`) | **52,65** | **40,13** | 48,13 |
| **3. Urbana & Térmica ($I_{\text{Urb}}$)** | **30%** | Proxy de risco térmico (`50%`) + Déficit de calçada (`30%`) + Déficit de iluminação pública ×15 (`20%`) | **69,69** | **55,51** | 40,63 |
| **IEVS Base Global** | **100%** | Combinação linear ponderada ($0{,}40 \cdot I_{\text{Renda}} + 0{,}30 \cdot I_{\text{Hab}} + 0{,}30 \cdot I_{\text{Urb}}$) | **66,17 / 100** | **52,98 / 100** | **40,19 / 100** |

### 5.3. Análise de Sensibilidade (Robustez do Ranking)
No simulador interativo da aplicação (`Tela 4 — Energia & Simulador IEVS`) e no pacote auditado pelo ETL (`observatorio_bundle.json`), o teste de sensibilidade sob os **4 cenários oficiais de ponderação** confirma robustez absoluta do ordenamento:
- **Cenário 1 — Base Multidimensional (`40% / 30% / 30%`):** Beiru **`66,17`** vs Pernambués **`52,98`** vs Salvador `40,19` (`+13,19 pts`)
- **Cenário 2 — Ênfase Econômica / Tarifária (`60% / 20% / 20%`):** Beiru **`68,67`** vs Pernambués **`55,55`** vs Salvador `38,10` (`+13,12 pts`)
- **Cenário 3 — Ênfase Climática / Conforto Térmico (`25% / 25% / 50%`):** Beiru **`66,42`** vs Pernambués **`52,97`** vs Salvador `40,83` (`+13,45 pts`)
- **Cenário 4 — Pesos Iguais (`33,3% / 33,3% / 33,4%`):** Beiru **`65,34`** vs Pernambués **`52,12`** vs Salvador `40,89` (`+13,22 pts`)

Em qualquer combinação convexa de pesos, **Beiru / Tancredo Neves supera Pernambués simultaneamente nas três subdimensões** ($73{,}67 > 60{,}71$; $52{,}65 > 40{,}13$; $69{,}69 > 55{,}51$), o que indica que a ordem entre os dois bairros não é um artefato da escolha de pesos. Isso não valida o IEVS como medida de pobreza energética: os limiares de normalização e a seleção de variáveis continuam sendo escolhas da equipe.

---

## 6. Conclusão

A construção do **Observatório de Vulnerabilidade Socioenergética de Salvador** demonstra como a engenharia de software fullstack aliada ao rigor estatístico permite transformar bases brutas complexas (Censo 2022 IBGE, IVS IPEA e Anuário EPE) em inteligência territorial acionável. Enquanto **Beiru / Tancredo Neves** exige intervenções urgentes e integradas de proteção de renda/Tarifa Social, eficiência energética, arborização e coleta modal leve devido à sua hiperdensidade (`23.425,5 hab/km²`) e vulnerabilidade generalizada (`85,92%` dos setores válidos de baixa renda, **IEVS = 66,17**), **Pernambués** (**IEVS = 52,98**) demanda políticas focalizadas espacialmente que superem a ilusão de sua média global e ataquem diretamente os `72 setores censitários` vulneráveis e os `~983 domicílios` ainda desprovidos de coleta de resíduos.
