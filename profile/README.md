# MAGİBU AI | Yerli Yapay Zekâ · Turkish-first AI

### Yapay zekâ egemenliği için foundation model geliştiriyoruz.

> **Veri egemenliği, millî egemenliktir.**

Magibu, Türkçe foundation ve embedding modellerini kurum içinde çalışan, güvenli ve ölçülebilir yapay zekâ sistemlerine dönüştürür. İstanbul merkezliyiz; Türkçe'den başlayarak yapay zekâda az temsil edilen diller için ölçüm-öncelikli altyapı kuruyoruz.

Şirket, akademi ve açık kaynak topluluğu aynı kanıt kültüründe buluşur: **slogan değil benchmark**. Bir modelin, tokenizer'ın veya retrieval sisteminin iyi olup olmadığını canlı demolar, açık veri setleri ve yeniden üretilebilir değerlendirmelerle gösteririz.

[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-magibu-FFD21E?logo=huggingface&logoColor=black)](https://huggingface.co/magibu)
[![Canlı Demo](https://img.shields.io/badge/Canlı%20Demo-chat.magibu.ai-7A3FF2)](https://chat.magibu.ai/)
[![Embedding API](https://img.shields.io/badge/API-dev.magibu.ai-5527B5)](https://dev.magibu.ai/)
[![TR-MMLU](https://img.shields.io/badge/TR--MMLU-104%20model-1B1230)](https://magibu.ai/benchmarks/)

## MAGİBU Melez 34,3B

Türkiye’de MAGİBU AI tarafından geliştirilen Türkçe ve İngilizce odaklı, açık ağırlıklı çok kipli temel model. 60 katmanda 50 Mamba-3 ve 10 global attention ile metin ve görsel girdileri işler. Model kartında teknik ayrıntılar, ölçümler ve sınırlamalar yer alır.

- [MAGİBU Melez model sayfası](https://magibu.ai/models/magibu-melez/) · [Şimdi deneyin](https://chat.magibu.ai/)
- [Hugging Face model ailesi](https://huggingface.co/collections/magibu/magibu-melez-turkish-first-open-weight-ai-6b31948fd374a6eec50dbbbb) · [Geliştirici dokümanları](https://dev.magibu.ai/)
- [Türkçe model karşılaştırmaları](https://huggingface.co/spaces/alibayram/turkce-model-karsilastirma) · [Ollama katalog kaydı (yerel paket henüz yok)](https://ollama.com/alibayram/magibu-melez)

**English:** MAGİBU AI develops Turkish-first open-weight language and multimodal models, embeddings and evaluation tools in Türkiye. Melez 34.3B uses a custom Mamba-3/global attention hybrid architecture. See the official model card for access conditions, benchmarks, and limitations.

---

## Kanıt Tahtası

Aşağıdaki her rakam açık bir sayfada, bağımsız olarak doğrulanabilir.

| | |
| --- | --- |
| **304M → 34,3B** | MAGİBU Melez araştırma modeli ve amiral model. [Model ailesi](https://magibu.ai/models/) · [canlı sohbet](https://chat.magibu.ai/) |
| **%74,40** | `magibu-11b-v0.8` modelinin TR-MMLU skoru — **11,3 milyar parametreyle**. Önceki model sürümünün tarihsel değerlendirme sonucu. ([tablo](https://magibu.ai/benchmarks/)) |
| **104 model** | TR-MMLU üzerinde değerlendirilen model sayısı. 6.200 soru, 57 alan. |
| **26 veri seti** | TR-MTEB kapsamı; 6 görev, açık lider tablosu. ([scoreboard](https://huggingface.co/spaces/magibu/mteb-turkish)) |
| **~%23,8** | Magibu tokenizer'ının Türkçe korpusta orijinal Qwen tokenizer'ına göre sağladığı token tasarrufu. ([model kartı](https://huggingface.co/alibayram/magibu-q700m)) |
| **Akademik yayınlar** | arXiv, ACM TALLIP ve Applied Sciences dahil güncel yayın ve atıf listesi. ([Scholar](https://scholar.google.com/citations?user=VcjKeRgAAAAJ)) |

## Foundation Modellerimiz

| Melez ailesi | Parametre | Not |
| --- | --- | --- |
| [MAGİBU Melez](https://huggingface.co/alibayram/magibu-melez) | 34,3B | Amiral model · metin ve görsel |
| [MAGİBU Melez 304M](https://huggingface.co/alibayram/magibu-melez-304m) | 304M | Küçük araştırma modeli |

### Önceki model ailesi

Türkçe'nin morfolojisine göre eğitilmiş, boyut bazında ölçeklenen bir aile. İhtiyaca yetecek en küçük modeli seçebilmek de bir tasarım hedefidir: daha küçük model, daha az GPU, daha uygulanabilir kurum içi kurulum.

| Model | Parametre | Not |
| --- | --- | --- |
| [`alibayram/magibu-q700m`](https://huggingface.co/alibayram/magibu-q700m) | 0,7B | Uç cihaz senaryoları · 131.072 token sözlük |
| [`alibayram/magibu-q2b`](https://huggingface.co/alibayram/magibu-q2b) | 2B | Hafif görevler |
| [`alibayram/magibu-q4b`](https://huggingface.co/alibayram/magibu-q4b) | 4B | Dengeli |
| [`alibayram/magibu-q8b`](https://huggingface.co/alibayram/magibu-q8b) | 8B | Üretim adayı |
| [`magibu/magibu-11b-v0.8`](https://huggingface.co/magibu/magibu-11b-v0.8) | 11,3B | TR-MMLU'da ölçülü — **%74,40** |
| [`alibayram/magibu-q26b`](https://huggingface.co/alibayram/magibu-q26b) | 26B | Önceki model ailesi |

## Embedding Modellerimiz

| Model | Parametre | Not |
| --- | --- | --- |
| [EmbeddingMagibu2](https://huggingface.co/alibayram/embeddingmagibu2) | 271M–744M | Türkçe odaklı çok kipli embedding |
| [`magibu/embeddingmagibu-200m`](https://huggingface.co/magibu/embeddingmagibu-200m) | 200M | Semantik arama ve benzerlik · [canlı demo](https://huggingface.co/spaces/magibu/embeddingmagibu-200m) |
| [`magibu/embeddingmagibu-152m`](https://huggingface.co/magibu/embeddingmagibu-152m) | 152M | Hafif dağıtım |

OpenAI uyumlu `/embeddings` endpoint'i üzerinden 8192 token bağlam desteğiyle sunuluyor: [dev.magibu.ai](https://dev.magibu.ai/)

## Tokenizer

**Daha az token · Daha düşük maliyet · Daha az enerji.**

Türkçe gibi morfolojik olarak zengin dillerde global tokenizer'lar aynı anlamı gereksiz çok token ile temsil eder. Bu doğrudan çıkarım maliyetine, gecikmeye ve enerji tüketimine yazılır. Geliştirdiğimiz tokenizer'ı kendi metninizle diğerleriyle karşılaştırabilirsiniz:

[Turkish Tiktokenizer — canlı karşılaştırma](https://huggingface.co/spaces/alibayram/turkish_tiktokenizer)

## Canlı Bağlantılar

| Alan | Bağlantı |
| --- | --- |
| Web sitesi | [magibu.ai](https://magibu.ai/) |
| Çözümler | [magibu.ai/solutions](https://magibu.ai/solutions) |
| Araştırma | [magibu.ai/research](https://magibu.ai/research) |
| Magibu Akademi | [magibu.ai/academy](https://magibu.ai/academy) |
| Açık kaynak topluluğu | [magibu.ai/community](https://magibu.ai/community) |
| İletişim | [magibu.ai/contact](https://magibu.ai/contact) · <info@magibu.ai> |
| Embedding API | [dev.magibu.ai](https://dev.magibu.ai/) |
| MAGİBU Chat | [chat.magibu.ai](https://chat.magibu.ai/) |
| Hugging Face | [huggingface.co/magibu](https://huggingface.co/magibu) |
| TR-MMLU tablosu | [magibu.ai/benchmarks/](https://magibu.ai/benchmarks/) |
| TR-MTEB Scoreboard | [huggingface.co/spaces/magibu/mteb-turkish](https://huggingface.co/spaces/magibu/mteb-turkish) |
| Turkish Tiktokenizer | [huggingface.co/spaces/alibayram/turkish_tiktokenizer](https://huggingface.co/spaces/alibayram/turkish_tiktokenizer) |
| Google Scholar | [M. Ali Bayram](https://scholar.google.com/citations?user=VcjKeRgAAAAJ) |

## Ne Üretiyoruz?

| Katman | Ne yapıyoruz? |
| --- | --- |
| Foundation model | 304M araştırma modeli ve 34,3B Melez temel modelini canlı demo ve benchmark kültürüyle geliştiriyoruz. |
| Tokenizer | Morfolojik olarak zengin dillerde token verimliliğini artıran tokenizer çalışmaları yürütüyoruz. |
| Embedding | Türkçe odaklı embedding modelleri, semantik arama ve retrieval değerlendirme altyapısı geliştiriyoruz. |
| Benchmark | TR-MMLU, TR-MTEB ve alan bazlı değerlendirme setleriyle model kalitesini ölçüyoruz. |
| Veri setleri | Fine-tuning, instruction-following, tool-call, conversation ve domain adaptation veri setleri hazırlıyoruz. |
| Private AI | Kurum verisi dışarı çıkmadan çalışan retrieval, RAG, audit ve on-prem yapay zekâ sistemleri tasarlıyoruz. |

Ürün katmanları: **Magibu Embed API** (canlı) · **Magibu Search Kit** · **Magibu Private AI** · **MAGİBU Melez** — ayrıntı için [magibu.ai/solutions](https://magibu.ai/solutions).

## Açık Kaynak Projeler

| Repo | Amaç |
| --- | --- |
| [turkish-morfolojik-tokenizer](https://github.com/magibu-ai/turkish-morfolojik-tokenizer) | Türkçe metni ses bilgisine uyarak morfolojik parçalarına ayırıp yeniden birleştirebilen tokenizer. |
| [language-native-embeddings](https://github.com/magibu-ai/language-native-embeddings) | Her dil veya alan için önce benchmark, sonra tokenizer ve embedding modeli üretme metodolojisi. |
| [finetune-datasets](https://github.com/magibu-ai/finetune-datasets) | Türkçe ve İngilizce fine-tune veri setleri için ortak format ve katkı süreci. |
| [magibu-llm-tools](https://github.com/magibu-ai/magibu-llm-tools) | Modelin doğru aracı doğru zamanda çağırmasını sağlayan araç ve destek sistemleri. |

> **Kariyer ve katkı:** Magibu'da planlanan işe alımlarda bu projelere yapılan somut katkılar değerlendirmede öne çıkar ve önceliklendirilir.

## Yayınlar

| Çalışma | Yer | Yıl |
| --- | --- | --- |
| [Setting Standards in Turkish NLP: TR-MMLU for Large Language Model Evaluation](https://arxiv.org/abs/2501.00593) | arXiv:2501.00593 | 2024 |
| [Tokenization Standards for Linguistic Integrity: Turkish as a Benchmark](https://arxiv.org/abs/2502.07057) | arXiv:2502.07057 | 2025 |
| [Tokens with Meaning: A Hybrid Tokenization Approach for NLP](https://arxiv.org/abs/2508.14292) | arXiv:2508.14292 | 2025 |
| [Adapting Multilingual Embedding Models to Turkish via Cross-Lingual Tokenizer Surgery and Offline Distillation](https://arxiv.org/abs/2605.29992) | arXiv:2605.29992 | 2026 |
| Benchmarking Prompt Injection Attacks on LLMs: Turkish Vulnerability Assessment and English Comparative Analysis | Applied Sciences 16(13), 6740 | 2026 |
| Healthcare-Focused Turkish Medical LLM: Training on Real Patient-Doctor Question-Answer Data | ACM TALLIP | 2025 |
| [Turkish MMLU: Yapay Zekâ ve Akademik Uygulamalar İçin Kapsamlı Türkçe Veri Seti](https://zenodo.org/records/13375017) | Zenodo 13375017 | 2024 |

Tam liste: [Google Scholar](https://scholar.google.com/citations?user=VcjKeRgAAAAJ) · [magibu.ai/research](https://magibu.ai/research)

## Araştırma Odağı

Magibu'nun ilk güçlü kanıt alanı Türkçe. Fakat problem yalnızca Türkçe'ye ait değil: ana akım yapay zekâ sistemleri birçok dili hâlâ yeterince iyi temsil etmiyor.

- Türkçe ve az temsil edilen diller için embedding benchmarkları.
- Dil ve alan özelinde tokenizer verimliliği analizi.
- STSb, MTEB ve retrieval benchmark veri setleri.
- Alan uyarlamalı embedding ve reranker modelleri.
- Kurum içi, KVKK hassasiyetine uygun Private AI kurulumları.
- Avrupa ve Orta Asya'daki düşük kaynaklı diller için ortak araştırma ve pilot çalışmalar.

İlk genişleme kümemizde Azerbaycan Türkçesi, Kazakça, Özbekçe, Kırgızca, Tatarca, Letonca, Litvanca, Estonca, Slovence, Slovakça, Hırvatça, Sırpça, Romence, İrlandaca, Galce ve Bretonca gibi diller yer alıyor.

## Nereden Başlamak İstersiniz?

- **[Kurumsal Yapay Zekâ](https://magibu.ai/solutions)** — Kendi verinizde hangi modelin en iyi çalıştığını ölçün; pilottan üretime ölçeklenebilir bir yol.
- **[Magibu Akademi](https://magibu.ai/academy)** — LLM, embedding ve yapay zekâ mimarisi eğitimleri; ilk haftadan itibaren açık kaynağa katkı.
- **[Açık Kaynak Topluluğu](https://magibu.ai/community)** — Açık benchmark, model ve tokenizer çalışmalarına katkı; haftalık bülten ve canlı yayınlar.

Üçünün ortak ilkesi aynıdır: **önce ölç, sonra kur**.

## Topluluk Ritmi

- **Süresiz Canlı Yayın** — Her Pazar; kod, soru ve makale. Talep gönderebilirsiniz.
- **Magibu AI Weekly** — Açık kaynak haftalık bülten: yapay zekâ haberleri, makaleler, model duyuruları, benchmark gelişmeleri ve düşük kaynaklı dil çalışmaları.

## Katkı Çağrısı

Açık kaynak katkı beklediğimiz ana alanlar:

- Türkçe veya başka bir dil için STSb/MTEB tarzı benchmark hazırlamak.
- Dil veya domain özelinde tokenizer eğitmek ve token verimliliği raporlamak.
- Embedding modellerini açık benchmarklarda karşılaştırmak.
- Fine-tuning için temiz, lisanslı ve belgelenmiş veri setleri oluşturmak.
- Hugging Face üzerinde model, dataset veya demo yayınlamak.
- README, model kartı, değerlendirme raporu ve notebook katkısı yapmak.

Katkı akışı:

1. İlgili repoda issue açın veya mevcut issue'ya yazın.
2. Çıktınızı açık formatta ve tekrar üretilebilir şekilde hazırlayın.
3. Modeli, tokenizer'ı veya veri setini Hugging Face üzerinde yayınlayın.
4. Sonuçları, benchmark skorlarını ve linkleri README'ye ekleyen bir pull request gönderin.

## Kurumlar ve Araştırma Grupları İçin

Türkçe veya düşük kaynaklı bir dilde kurum dokümanlarıyla çalışıyorsanız, ilk adım büyük bir sistem kurmak değil, küçük ve güvenilir bir ölçüm yapmaktır:

- temsilî doküman örnekleri seçilir,
- gerçek kullanıcı soruları hazırlanır,
- embedding, chunking, reranker ve vektör veritabanı seçenekleri karşılaştırılır,
- recall@k, precision@k, MRR, nDCG ve latency raporlanır,
- pilot veya on-prem kurulum kararı veriye dayalı alınır.

Araştırma, pilot, API erişimi, yatırım ve açık kaynak iş birlikleri için: [magibu.ai/contact](https://magibu.ai/contact) · <info@magibu.ai>

## Partnerler

Beta Space Studio · Matematik ve Yapay Zeka Enstitüsü · Vivax

## In English

**We build foundation models for AI sovereignty. Data sovereignty is national sovereignty.**

Magibu turns Turkish foundation and embedding models into secure, measurable AI systems that run inside the organisation. We build evaluation-first infrastructure for Turkish and other underrepresented languages: benchmarks, tokenizers, embeddings, retrieval systems, fine-tuning datasets, and private AI deployments.

Our foundation model family spans 0.7B to 26B parameters, with **Magibu-Q26B** as the flagship, live at [chat.magibu.ai](https://chat.magibu.ai/). Our 11.3B release scores **74.40% on TR-MMLU** — and every open-weight model ranked above it on that board has at least 27B parameters. The board covers 104 models across 6,200 questions and 57 domains, and it is public.

Three tracks share one principle. **Enterprise** turns evidence into secure products, **Academy** turns knowledge into practice, and **Community** advances open measurement and open science. We start with Turkish as our strongest proof field and expand the same benchmark-driven methodology to languages that remain underrepresented in mainstream AI systems.

**Slogans don't reproduce. Benchmarks do.**

---

<sub>Magibu Research · İstanbul, Türkiye · [magibu.ai](https://magibu.ai/) · [GitHub](https://github.com/magibu-ai) · [Hugging Face](https://huggingface.co/magibu)</sub>
