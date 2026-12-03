---
name: d0nor
description: Use when the task is to FIND GitHub repositories/projects/donors for a goal — "caça donors", "busca repos no GitHub", "quem já resolveu X", "que projeto existe pra Y", assembling a donor shelf, or BEFORE any repo-discovery research. One deterministic CLI call returns a judgeable ranking (donor-score, README briefs, health signals); the agent judges inline — never subagents for discovery. NOT for searching the local disk, NOT for library API docs (use Context7), NOT for deep multi-source research reports (deep-research, separate opt-in).
---

# d0nor — caçada one-shot de donors no GitHub

**Por que existe (provado 2026-07-20):** consenso independente de 10 agentes de pesquisa — o modo
mais eficiente de descobrir repos é um funil de 2 estágios: colheita **determinística a custo
zero de token**, julgamento LLM **só na shortlist**. O CLI `d0nor` É o estágio 1 empacotado;
VOCÊ é o estágio 2. Descoberta de repo NUNCA usa subagente/fan-out — uma esquadrilha de agentes
chegou exatamente a essa conclusão, e o custo dela foi a lição.

## Rito (1 chamada + 1 julgamento inline)

1. **Expanda sinônimos VOCÊ mesmo** (2–4 termos, sempre incluindo inglês): cada termo vira uma
   rede própria. Ex.: `"soccer prediction" "football prediction"` — a fraqueza nº1 de keyword
   search se resolve aqui, de graça, na autoria da chamada.
2. **UMA chamada**, escolhendo redes pelo objetivo:
   ```sh
   d0nor "<t1>" "<t2>" [--topic X] [--mine] [--code "pat"] [--lang L] --briefs 8
   ```
   - `--topic`: tag curada (semântica de graça) quando o domínio tem topic estabelecido.
   - `--mine`: minera as top-2 awesome lists (curadoria humana em escala) — ligue por default
     em domínio maduro.
   - `--code "pat"`: acha repo pelo CONTEÚDO (implementações que a descrição não anuncia).
   - `--briefs N`: anexa README + topics + sinais dos top-N — o material de julgamento vem
     na mesma resposta; não faça segunda rodada de leitura.
3. **Julgue inline** com o que veio: donor-score já pesa stars×frescor×licença; os sinais
   desmascaram (size gigante = data-dump, não lib; issues/forks/watchers = comunidade real;
   `fork!` = procure o original; `📚` = índice, não donor).
4. **Leia o rodapé/meta SEMPRE** antes de concluir "não existe": `cobertura_parcial: true`
   (ou aviso de rede FALHOU) = re-rode, não conclua. Exit codes: 0 ok · 1 onda 1 inteira caiu ·
   2 uso inválido.

## Etapa 0 e etapa final — o norte dos líderes (obrigatória)

Regra: "sempre que estivermos estudando ou desenvolvendo algo, é obrigatório baixar o manual dos maiores
exponentes do software que estamos construindo... norte para começar e já fazer melhor resolvendo os problemas
que os usuários relatam ou que eles sempre sonharam". Provado numa caçada de plugins de áudio (EQ dinâmico, supressor de ressonância, restauração).

**Antes da chamada (etapa 0):**
1. **Manuais dos líderes da categoria**, só do site oficial do fabricante (ex.: Pro-Q → fabfilter.com/help;
   soothe → oeksound.com/manuals; RX → native-instruments.com). Salvar na pasta de pesquisa do projeto
   (`research/manuals/` + README com URL de cada um). PDF → texto sem dependência:
   ```swift
   // swift pdf2txt.swift in.pdf out.txt  (PDFKit, vem no macOS)
   import PDFKit; let a = CommandLine.arguments
   let d = PDFDocument(url: URL(fileURLWithPath: a[1]))!; var s = ""
   for i in 0..<d.pageCount { s += "\n=== page \(i+1)\n" + (d.page(at: i)?.string ?? "") }
   try! s.write(toFile: a[2], atomically: true, encoding: .utf8)
   ```
2. **O manual dá o VOCABULÁRIO**: tire dele 2–4 termos técnicos do domínio para a expansão de sinônimos
   (no nicho "soothe", keyword genérica voltou quase vazia; termos como "spectral compressor", "resonance",
   "dynamic EQ" + `--code` é que acharam donors).

**Depois do ranking (etapa final):**
3. **Voz do usuário** (é pesquisa, não descoberta de repo → vai para um agente de pesquisa, não para o d0nor): queixas
   recorrentes, desejos "queria que fizesse...", o que amam; fóruns (Gearspace, KVR, Reddit), reviews. Fecha com
   "o que isso decide no nosso design". Arquivo `research/user-voice/USER-VOICE.md`.
4. **Licença do finalista conferida por você**, não pelo badge: `gh api repos/O/R --jq .license.spdx_id` + o
   arquivo LICENSE + licenças por pasta/módulo (chowdsp_utils mistura BSD com GPL por módulo; badge "other"
   escondia GPL no noise-repellent; repo sem LICENSE = sem direito de uso).
5. **Rejeite iscas**: repos "patcher"/"setup guide"/"R2R" de produto comercial são crack ou malware; não abra.
6. **Patente** do líder quando o produto é de algoritmo (busca "<empresa> patent"): registre o que evitar.

Uso dos manuais: comportamento, faixas de parâmetro, padrões, fluxo. Nunca copiar texto, nomes ou marcas para o
produto; código GPL/AGPL só via clean room; descompilar binário do líder não faz parte do rito (EULA).

## Referência rápida

`d0nor --help` é a verdade completa. Defaults: ≥20★, push ≤18 meses, ranking de 25.
`--json` devolve `{meta, results}` — meta carrega redes rodadas, falhas e cobertura; briefs
ganham `signals` (issues/forks/watchers/size_kb/criado).

## Reservas — quando keyword/topic não cobre o território

- **OSS Insight** (ossinsight.io): SQL/linguagem natural sobre o GitHub inteiro; fura o teto
  de 1.000 resultados e o rate limit. Perguntas compostas de mercado/tendência.
- **Hugging Face Hub**: alvo é MODELO de IA → filtrar por tarefa lá ANTES de ir ao GitHub.
- **DeepGit** (`zamalali/DeepGit`): descoberta semântica (embeddings sobre READMEs) quando o
  vocabulário do domínio é desconhecido.
- **gitingest/repomix**: digerir o finalista escolhido para avaliação profunda.

## Manutenção

Fonte canônica: `d0nor` neste diretório; instale com um symlink no PATH (veja o README). Donor da ideia: `chriscarrollsmith/github_repo_classifier`. Gaveta consciente — só
abrir se o rate limit doer de verdade: GraphQL batching das fases REST; cache/`--refine`.
Flakiness conhecida do GitHub: `gh search code` (motor legado) 503a e o REST às vezes devolve
vazio — retry 3× com backoff progressivo já embutido; falha sobrevivente SEMPRE aparece no
rodapé/meta (lei: nunca silêncio).
