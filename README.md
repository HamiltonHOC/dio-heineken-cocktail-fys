# CocktAIl FYS — Copiloto B2B de Canal Noturno e Margem no Balcão

Projeto desenvolvido para o desafio **Copiloto de Vendas com IA para Atendimento ao Cliente** do Bootcamp **HEINEKEN — Inteligência Artificial Aplicada a Vendas** (DIO).

- **Simulador Interativo no Ar (GitHub Pages):** `https://hamiltonhoc.github.io/dio-heineken-cocktail-fys/`
- **Base de Conhecimento Estruturada:** pasta [`knowledge/`](knowledge/)
- **System Prompt Operacional (Claude / Gemini):** [`prompts/system-prompt-cocktail-fys.md`](prompts/system-prompt-cocktail-fys.md)

---

## 1. Tema Escolhido e Tese Comercial

O tema escolhido foi a marca **FYS** (grupo **HEINEKEN**), com uma leitura estratégica diferente da abordagem padrão focada exclusivamente em padarias: a metodologia **CocktAIl FYS** (onde **AI** entra no centro do processo comercial para preparar o vendedor antes da visita).

Na live oficial do desafio, o time de Trade Marketing mostrou números claros sobre o subcanal de padarias: cerca de **72.000 padarias** no Brasil (**15.000** no estado de São Paulo; **6.000** na Grande SP), movimentando **245–246 mil hectolitros/ano** em refrigerante *single serve* sem cola, onde a **FYS** captura **0,9%**. O motivo operacional também ficou explícito na live: o vendedor de portfólio da **HEINEKEN** prioriza bares e casas noturnas — onde gira o maior volume de cerveja — e não existe orçamento para montar uma força de vendas paralela dedicada a bater na porta de 72 mil padarias todos os dias.

Além da falta de braço, há uma trava comportamental: no balcão da padaria, o consumidor habitual pede marcas tradicionais de cola ou guaraná no piloto automático. Brigar de saída contra hábito cristalizado sem marca conhecida sai caro.

Minha tese com o **CocktAIl FYS** resolve o sequenciamento sem atacar o canal de volume:

1. **Custo comercial incremental zero:** o vendedor da **HEINEKEN** já entra toda semana em bares, bares universitários, rooftops e casas noturnas com cadastro ativo e caminhão na rota para entregar cerveja.
2. **Recrutamento geracional ("pegar o consumidor novo para formar o habitual"):** é na noite que o jovem adulto — público-alvo declarado da **FYS** — está socializando e aberto a experimentar sabores novos, reduzir açúcar (**48%** dos consumidores buscam menos açúcar) e consumir opções Zero (**15%** do volume da **FYS** e o segmento que mais cresce). Quem prova e aprova **FYS** no drink ou no mocktail de sexta à noite reconhece a lata e puxa a compra na padaria e no mercado durante a semana.
3. **Economia de balcão (multiplicador de margem):** na geladeira fechada, a lata de referência (~R$ 3,19 citada na live) briga por poucos reais de lucro. Quando o vendedor posiciona a **FYS** como mixer de drink alcoólico (+18) ou base de **Mocktail Zero**, a mesma lata sustenta copos de alto ticket e monetiza o cliente da mesa que não está bebendo álcool e hoje só deixa dinheiro numa água com gás.

---

## 2. Usuário Principal e Problema Resolvido

- **Usuário principal:** Vendedor de portfólio da **HEINEKEN** em rota B2B de canal noturno (e, por extensão, gerentes e donos de bares, pubs e boates na negociação do pedido semanal).
- **Problema de vendas resolvido:** O vendedor entra no bar focado em fechar cerveja e não tem 15 minutos sobrando para montar argumento financeiro de refrigerante, adaptar carta de drinks à realidade do balcão (com ou sem bartender) e quebrar as objeções clássicas do dono do bar (*"geladeira lotada"*, *"ninguém pede FYS"*, *"não tenho bartender"*).

---

## 3. Abordagem: Copiloto B2B + Simulador Web Interativo

Estruturei a solução em três camadas integradas, todas sem chave de API exposta e prontas para uso imediato:

1. **Simulador B2B Interativo ([`index.html`](index.html)):** Ferramenta web em tela única onde o vendedor seleciona o perfil da casa (*Boteco Moderno*, *Bar Universitário*, *Pub/Rooftop* ou *Balada*), a estrutura real do balcão (*Copeiro Rápido < 30s direto no copo* vs. *Bartender Fixo < 45s*) e a objeção principal do dono, recebendo na hora:
   - Conta comparativa de lucro bruto por lata (Lata Pura vs. Drink com **FYS** +18 vs. Mocktail **FYS Zero**) com premissas ilustrativas configuráveis;
   - Pedido inicial enxuto de teste para 15 dias por SKU;
   - Plus operacional de **Carta Expressa** (sempre **2 alcoólicos +18 + 1 Mocktail Zero obrigatório**, sem marcas concorrentes de destilados);
   - Pitch verbal de 45 segundos, resposta seca à objeção e texto pronto de display/lousa no tom autoirônico da **FYS**.
2. **Base de Conhecimento Modular ([`knowledge/`](knowledge/)):** Cinco arquivos temáticos separando rigorosamente dados verificados da live oficial, tese comercial, guia operacional de mixologia abaixo de 40 segundos, playbook de 6 objeções B2B e premissas de conformidade.
3. **System Prompt Copiloto ([`prompts/system-prompt-cocktail-fys.md`](prompts/system-prompt-cocktail-fys.md)):** Instruções rígidas para **Claude** ou **Gemini** com travas contra alucinação de dados internos, proibição de receitas complexas para bar sem bartender e exigência permanente de opção Zero e aviso `+18`.

---

## 4. Base de Conhecimento Utilizada

Todo o contexto factual da marca foi extraído do repositório oficial de apoio da DIO e da transcrição da live com o time da **FYS**:

- [`knowledge/contexto-marca-fys.md`](knowledge/contexto-marca-fys.md) — Relançamento de 2021, lata exclusiva 350 ml (*single serve*), ausência de sabor cola, portfólio (Guaraná da Amazônia líder, Limão Siciliano, Laranja-Pera com 10% de suco vs. 2,5% da média, Tônica com toque de Limão Siciliano), redução de 50% de açúcar (45% na Tônica), 48% buscando menos açúcar, linha Zero em 15% do volume, ticket médio referência ~R$ 3,19/lata, cobertura acima de 70% do consumo nacional (fora Região Norte) e tom autoirônico.
- [`knowledge/tese-canal-noturno.md`](knowledge/tese-canal-noturno.md) — Cruzamento dos dados de padarias (72 mil PDVs, 245–246 mil hl/ano, 0,9% share) com o custo comercial zero e efeito volante do canal noturno.
- [`knowledge/produtos-e-mixologia-fys.md`](knowledge/produtos-e-mixologia-fys.md) — Aplicação de cada SKU no balcão em menos de 40 segundos, usando apenas destilados genéricos do estoque padrão da casa.
- [`knowledge/objecoes-donos-de-bar.md`](knowledge/objecoes-donos-de-bar.md) — Medo real, contra-argumento de 30 segundos e fechamento de baixo risco para 6 objeções B2B.
- [`knowledge/fontes-e-premissas.md`](knowledge/fontes-e-premissas.md) — Separação explícita entre fatos da live e estimativas ilustrativas configuráveis de CMV/preço no bar, além das regras de conformidade `+18`.

---

## 5. Exemplos Reais de Uso e Simulação Gerada

### Cenário A: Bar Universitário / Esquenta (Copeiro Rápido sem Bartender)

**Entrada do vendedor:**
- Casa: Bar Universitário com alta rotação de sexta-feira.
- Balcão: Copeiro rápido sem bartender (não pode travar fila com coqueteleira).
- Objeção prevista: *"Meu público só quer bebida alcoólica forte ou energético."*
- Premissas ilustrativas configuradas: Custo ref. lata R$ 3,19 | Venda lata pura R$ 7,00 | Drink c/ FYS (+18) R$ 22,00 (insumos extras R$ 5,00) | Mocktail Zero R$ 14,00 (guarnição R$ 1,20).

**Saída gerada pela metodologia CocktAIl FYS:**
1. **Leitura e Pedido Inicial (15 dias):** 8 fardos (96 latas) divididos em **4 fardos de FYS Guaraná da Amazônia (Regular e Zero)** e **4 fardos de FYS Limão Siciliano (Regular e Zero)**. Entra no balcão de preparo de copões sem ocupar a porta principal de cerveja.
2. **Conta de Caixa *(estimativa ilustrativa configurável)*:** Lata pura deixa **R$ 3,81** brutos. No Copão Amazônia Leve (+18) a R$ 22,00, o lucro bruto por lata sobe para **R$ 13,81** (**3,6x** vs. lata pura). No Boost Amazônia Zero a R$ 14,00, deixa **R$ 9,61** (**2,5x**) no estudante que está segurando o ritmo ou dirigindo.
3. **Carta Expressa (< 30s direto no copo):**
   - *Copão Amazônia Leve (+18):* gelo cheio em copo 500 ml + 50 ml de destilado claro genérico + banda de limão espremida + 1 lata de **FYS Guaraná da Amazônia** (20s).
   - *Mule Direto de Balcão (+18):* gelo + 50 ml de vodka genérica + 1 lata de **FYS Limão Siciliano** + rodela de limão (25s).
   - *Boost Amazônia Zero (Mocktail obrigatório):* gelo + **FYS Guaraná da Amazônia Zero** + 2 fatias de limão + hortelã batida na mão (20s).
4. **Texto de Lousa / Display no Tom FYS:** *"Sobreviveu à aula das 7h e aos boletos da semana? Pede o Copão Amazônia Leve ou o Limão Siciliano Zero com hortelã (50% menos açúcar para não pesar o rolê). Não é o refri famoso de sempre, é do grupo HEINEKEN mesmo. (+18 para versões com álcool · Opção Zero disponível)"*

---

### Cenário B: Pub / Gastrobar / Rooftop (Bartender Fixo)

**Entrada do vendedor:**
- Casa: Pub / Rooftop de público jovem adulto (24–35 anos).
- Balcão: Bartender fixo (aceita finalização aromática ágil abaixo de 45 segundos).
- Objeção prevista: *"Já tenho outra tônica / Coca / Guaraná na casa."*
- Premissas ilustrativas configuradas: Custo ref. lata R$ 3,19 | Venda lata pura R$ 10,00 | Drink c/ FYS (+18) R$ 36,00 (insumos extras R$ 8,50) | Mocktail Zero R$ 22,00 (guarnição R$ 2,20).

**Saída gerada pela metodologia CocktAIl FYS:**
1. **Leitura e Pedido Inicial (15 dias):** 8 fardos (96 latas): **4 fardos de FYS Tônica Limão Siciliano (Regular e Zero)** + **2 fardos de FYS Laranja-Pera (10% suco)** + **2 fardos de FYS Limão Siciliano Zero**.
2. **Conta de Caixa *(estimativa ilustrativa configurável)*:** Lata pura rende **R$ 6,81**. No Gin Tônica Siciliana (+18) a R$ 36,00, rende **R$ 24,31** (**3,6x** vs. lata pura). No *Cold Brew Tonic Siciliano Zero* a R$ 22,00, rende **R$ 16,61** (**2,4x**) em cima do cliente que evita álcool durante a semana.
3. **Quebra da Objeção:** A **FYS** não pede remoção imediata da linha concorrente nem disputa preço por lata; entra como base cítrica já aromatizada com **45% menos açúcar na Tônica** e **10% de suco na Laranja-Pera**, cortando compra de xaropes caros no estoque e capturando ticket de R$ 22,00 no público Zero.
4. **Carta Expressa (< 45s):** *Siciliano & Alecrim G&T* (+18, gin genérico + **FYS Tônica Limão Siciliano**), *Sunset Laranja-Pera Spritz* (+18, espumante seco genérico + **FYS Laranja-Pera**), *Cold Brew Tonic Siciliano Zero* (**FYS Tônica Zero** + dose curta de café).

---

## 6. Estrutura do Repositório

```text
dio-heineken-cocktail-fys/
├── README.md
├── index.html
├── prompts/
│   └── system-prompt-cocktail-fys.md
└── knowledge/
    ├── contexto-marca-fys.md
    ├── tese-canal-noturno.md
    ├── produtos-e-mixologia-fys.md
    ├── objecoes-donos-de-bar.md
    └── fontes-e-premissas.md
```

---

## 7. Melhorias Futuras

1. **Integração com roteiro semanal do vendedor (CRM/WhatsApp):** Enviar na segunda-feira de manhã um resumo de 30 segundos para cada bar agendado na rota do dia com a conta de margem já pré-preenchida pelo histórico de cerveja daquela conta.
2. **Captura de conversão para o varejo diurno:** Rastrear o crescimento de pedidos de **FYS** em padarias e mercados de bairro nos raios próximos aos bares e casas noturnas ativados pelo programa, validando em campo o efeito de recrutamento geracional.
3. **Integração via API com LLM:** Conectar o fluxo do [`prompts/system-prompt-cocktail-fys.md`](prompts/system-prompt-cocktail-fys.md) a um back-end seguro (sem chave no front-end) para ler o cardápio real em PDF/foto do bar e gerar sugestões personalizadas sobre os destilados já cadastrados naquela casa.

---

## 8. Bônus Estratégico: Alavancas de Tração (Trade + Digital)

Como extensão natural do copiloto B2B sem exigir grandes orçamentos adicionais de mídia, duas frentes somam tração direta sobre o público jovem:

- **Frente Trade (Combos Promocionais em Bares e Restaurantes):** O próprio vendedor negocia na rota mecânicas simples apoiadas em bonificação controlada de fardos — como *Combo Happy Hour* (dois copos com **FYS**) ou *Combo Mesa* (na compra do balde de cerveja ou porção, o **Mocktail FYS Zero** sai com condição promocional para quem não bebe álcool ou dirige). Eleva o ticket da mesa e acelera a primeira prova sem corroer a margem do bar.
- **Frente Digital (Campanha UGC "Crie sua Mistura FYS"):** Ativação orgânica nas redes incentivando o público a criar, batizar no humor ácido da marca e compartilhar sua combinação marcando `@fysoficial`, usando a lógica **CocktAIl FYS** como ponto de partida e com incentivo concreto (como incluir as receitas escolhidas na carta oficial do `fys.com.br`). **Trava de conformidade (CONAR / Jurídico):** nas redes sociais abertas, a campanha foca exclusivamente em **Mocktails e versões Zero/não alcoólicas**, eliminando exposição indevida a menores de 18 anos e mantendo versões alcoólicas restritas ao ponto de venda físico (+18).

---

*Aviso de conformidade: Todos os preços finais de venda, custos adicionais de insumos no balcão e projeções de lucro apresentados no simulador são estimativas ilustrativas configuráveis pelo vendedor e não representam tabelas oficiais internas da HEINEKEN. Sugestões com bebidas alcoólicas aplicam-se exclusivamente a adultos (+18), com incentivo contínuo ao consumo responsável e oferta de opções Zero álcool.*

**Autor:** Hamilton de Oliveira Castro · [LinkedIn](https://www.linkedin.com/in/hamilton-castro-562a47113/)
