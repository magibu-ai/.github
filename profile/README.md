# Magibu

**Kapalı Devre. Açık Ara.**

Magibu, Türkçe'den başlayarak az temsil edilen diller için ölçüm-öncelikli yapay zekâ altyapısı geliştiren İstanbul merkezli bir teknoloji grubudur. Kendi geliştirdiğimiz foundation ve embedding modellerini; verinin kurumdan çıkmadığı, güvenli ve ölçülebilir sistemlere dönüştürüyoruz.

Şirket, akademi ve açık kaynak topluluğu aynı kanıt kültüründe buluşur: **slogan değil benchmark**. Bir modelin, tokenizer'ın veya retrieval sisteminin iyi olup olmadığını canlı demolar, açık veri setleri ve yeniden üretilebilir değerlendirmelerle gösteririz.

> Maksimum anlam, minimum karbon, güvenlik duvarınızın arkasında.

## Canlı Bağlantılar

| Alan                      | Bağlantı                                                                                                             |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| Web sitesi                | [magibu.ai](https://magibu.ai/)                                                                                      |
| Çözümler                  | [magibu.ai/solutions](https://magibu.ai/solutions)                                                                   |
| Embedding API             | [dev.magibu.ai](https://dev.magibu.ai/)                                                                              |
| Magibu Q3 Chat            | [chat.magibu.ai](https://chat.magibu.ai/)                                                                            |
| Araştırma                 | [magibu.ai/research](https://magibu.ai/research)                                                                     |
| Benchmarklar              | [magibu.ai/benchmarks](https://magibu.ai/benchmarks)                                                                 |
| Magibu Akademi            | [magibu.ai/academy](https://magibu.ai/academy)                                                                       |
| Açık kaynak topluluğu     | [magibu.ai/community](https://magibu.ai/community)                                                                   |
| Hugging Face              | [huggingface.co/magibu](https://huggingface.co/magibu)                                                               |
| TR-MTEB Scoreboard        | [huggingface.co/spaces/magibu/mteb-turkish](https://huggingface.co/spaces/magibu/mteb-turkish)                       |
| Turkish Tiktokenizer      | [huggingface.co/spaces/alibayram/turkish_tiktokenizer](https://huggingface.co/spaces/alibayram/turkish_tiktokenizer) |
| embeddingmagibu-200m Demo | [huggingface.co/spaces/magibu/embeddingmagibu-200m](https://huggingface.co/spaces/magibu/embeddingmagibu-200m)       |

## Ne Üretiyoruz?

Magibu'nun açık kaynak tarafı, Türkçe ve düşük kaynaklı diller için ölçülebilir yapay zekâ altyapısı üretir.

| Katman           | Ne yapıyoruz?                                                                                                 |
| ---------------- | ------------------------------------------------------------------------------------------------------------- |
| Benchmark        | TR-MMLU, TR-MTEB ve alan bazlı değerlendirme setleriyle model kalitesini ölçüyoruz.                           |
| Tokenizer        | Türkçe gibi morfolojik olarak zengin dillerde token verimliliğini artıran tokenizer çalışmaları yürütüyoruz.  |
| Embedding        | Türkçe odaklı embedding modelleri, semantik arama ve retrieval değerlendirme altyapısı geliştiriyoruz.        |
| Veri setleri     | Fine-tuning, instruction-following, tool-call, conversation ve domain adaptation veri setleri hazırlıyoruz.   |
| Foundation model | Magibu Q3 gibi Türkçe yetenekleri güçlü modelleri canlı demo ve benchmark kültürüyle geliştiriyoruz.          |
| Private AI       | Kurum verisi dışarı çıkmadan çalışabilen retrieval, RAG, audit ve on-prem yapay zekâ sistemleri tasarlıyoruz. |

## Açık Kaynak Projeler

| Repo                                                                                      | Amaç                                                                                            |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| [language-native-embeddings](https://github.com/magibu-ai/language-native-embeddings)     | Her dil veya alan için önce benchmark, sonra tokenizer ve embedding modeli üretme metodolojisi. |
| [finetune-datasets](https://github.com/magibu-ai/finetune-datasets)                       | Türkçe ve İngilizce fine-tune veri setleri için ortak format ve katkı süreci.                   |
| [turkish-morfolojik-tokenizer](https://github.com/magibu-ai/turkish-morfolojik-tokenizer) | Türkçe için morfoloji ve token verimliliği odaklı tokenizer araştırmaları.                      |
| [magibu-llm-tools](https://github.com/magibu-ai/magibu-llm-tools)                         | LLM, veri, değerlendirme ve model geliştirme süreçlerini destekleyen araçlar.                   |

## Araştırma Odağı

Magibu'nun ilk güçlü kanıt alanı Türkçe. Fakat problem yalnızca Türkçe'ye ait değil: ana akım yapay zekâ sistemleri birçok dili hâlâ yeterince iyi temsil etmiyor.

Bu yüzden orta vadeli araştırma çizgimiz şu başlıklara uzanıyor:

- Türkçe ve az temsil edilen diller için embedding benchmarkları.
- Dil ve alan özelinde tokenizer verimliliği analizi.
- STSb, MTEB ve retrieval benchmark veri setleri.
- Alan uyarlamalı embedding ve reranker modelleri.
- Kurum içi, KVKK hassasiyetine uygun Private AI kurulumları.
- Avrupa ve Orta Asya'daki düşük kaynaklı diller için ortak araştırma ve pilot çalışmalar.

İlk genişleme kümemizde Azerbaycan Türkçesi, Kazakça, Özbekçe, Kırgızca, Tatarca, Letonca, Litvanca, Estonca, Slovence, Slovakça, Hırvatça, Sırpça, Romence, İrlandaca, Galce ve Bretonca gibi diller yer alıyor.

## Üç Kol, Tek Kanıt Kültürü

Magibu üç koldan büyür:

- **Magibu Company**, ölçümle başlayan çalışmaları Embed API, Search Kit, Retrieval Audit ve Private AI ürünlerine dönüştürür.
- **Magibu Academy**, LLM, embedding, RAG ve model değerlendirme bilgisini üretim odaklı eğitimlerle yayar.
- **Magibu Community**, benchmarkları, veri setlerini, tokenizer araştırmalarını, model kartlarını ve açık kaynak katkılarını büyütür.

Üç kolun ortak ilkesi aynıdır: **önce ölç, sonra kur**.

## Katkı Çağrısı

Açık kaynak katkı beklediğimiz ana alanlar:

- Türkçe veya başka bir dil için STSb/MTEB tarzı benchmark hazırlamak.
- Dil veya domain özelinde tokenizer eğitmek ve token verimliliği raporlamak.
- Embedding modellerini açık benchmarklarda karşılaştırmak.
- Fine-tuning için temiz, lisanslı ve belgelenmiş veri setleri oluşturmak.
- Hugging Face üzerinde model, dataset veya demo yayınlamak.
- README, model kartı, değerlendirme raporu ve notebook katkısı yapmak.

Katkı akışı basit:

1. İlgili repoda issue açın veya mevcut issue'ya yazın.
2. Çıktınızı açık formatta ve tekrar üretilebilir şekilde hazırlayın.
3. Modeli, tokenizer'ı veya veri setini Hugging Face üzerinde yayınlayın.
4. Sonuçları, benchmark skorlarını ve linkleri README'ye ekleyen bir pull request gönderin.

## Kurumlar ve Araştırma Grupları İçin

Türkçe veya düşük kaynaklı bir dilde kurum dokümanlarıyla çalışıyorsanız, ilk adım büyük bir sistem kurmak değil, küçük ve güvenilir bir ölçüm yapmaktır.

Magibu Retrieval Audit yaklaşımıyla:

- temsilî doküman örnekleri seçilir,
- gerçek kullanıcı soruları hazırlanır,
- embedding, chunking, reranker ve vektör veritabanı seçenekleri karşılaştırılır,
- recall@k, precision@k, MRR, nDCG ve latency raporlanır,
- pilot veya on-prem kurulum kararı veriye dayalı alınır.

Araştırma, pilot, API erişimi ve açık kaynak iş birlikleri için [magibu.ai/contact](https://magibu.ai/contact) üzerinden bize ulaşabilirsiniz.

## Kısa İngilizce Özet

Magibu builds evaluation-first AI infrastructure for Turkish and other underrepresented languages: benchmarks, tokenizers, embeddings, retrieval systems, fine-tuning datasets, and private AI deployments. Company turns evidence into secure products, Academy turns knowledge into practice, and Community advances open measurement and open science. We start with Turkish as our strongest proof field and expand the same benchmark-driven methodology to languages that remain underrepresented in mainstream AI systems.
