# CSE 445 — Deep Learning · Ders Bilgileri

> **Not (Arşiv Durumu):** `CSE 445` dersi Akdeniz Üniversitesi Bilgisayar Mühendisliği bölümünde artık **Deep Learning** olarak açılmaktadır (eski *Introduction to Machine Learning* arşivi [CSE-445-Introduction-to-Machine-Learning](https://github.com/AkdenizOS/CSE-445-Introduction-to-Machine-Learning) reposunda korunmaktadır). Bu repo henüz yeni açıldığı için resmi dönem slaytları, syllabus PDF'i ve çıkmış sınav kâğıtları henüz eklenmemiştir. Aşağıdaki etkileşimli dersler ve alıştırma soruları, resmi dönem materyalleri eklenene kadar standart üniversite Derin Öğrenme çekirdek müfredatına (Goodfellow et al., *Deep Learning*; Zhang et al., *Dive into Deep Learning*) dayanır.

## Genel Bilgiler

| Alan | Bilgi |
|---|---|
| **Ders Kodu** | CSE 445 |
| **Ders Adı** | Deep Learning (Derin Öğrenme) |
| **Bölüm / Program** | Akdeniz Üniversitesi · Bilgisayar Mühendisliği (CSE) |
| **Sınıf / Yarıyıl** | 4. Sınıf · 7. Yarıyıl (Güz) |
| **AKTS** | 6 ECTS |
| **Ders Dili** | İngilizce |
| **Etkileşimli Okuyucu** | [akdenizos.org/lec/cse-445-dl/](https://akdenizos.org/lec/cse-445-dl/) |
| **Değerlendirme / Dönem Öğretim Üyesi** | Resmi syllabus `resources/syllabus/` altına eklendiğinde güncellenecektir |

## Önerilen Haftalık Konu Planı (Çekirdek Müfredat)

| Hafta | Bölüm | Konu | Etkileşimli Ders |
|---:|---|---|---|
| 1–2 | Vize | Yapay Sinir Ağları, MLP, Aktivasyon ve Kayıp Fonksiyonları | [neural-networks-and-activations](https://akdenizos.org/lec/cse-445-dl/?konu=neural-networks-and-activations) |
| 3–4 | Vize | Hesaplama Grafikleri, Geri Yayılım (Backpropagation) ve Başlatma | [backpropagation-and-computational-graphs](https://akdenizos.org/lec/cse-445-dl/?konu=backpropagation-and-computational-graphs) |
| 5–6 | Vize | Optimizasyon: SGD, Momentum, RMSProp ve Adam/AdamW | [optimization-and-gradient-descent](https://akdenizos.org/lec/cse-445-dl/?konu=optimization-and-gradient-descent) |
| 7 | Vize | Düzenlileştirme (L1/L2, Dropout) ve Normalizasyon (Batch/Layer Norm) | [regularization-and-normalization](https://akdenizos.org/lec/cse-445-dl/?konu=regularization-and-normalization) |
| 8–9 | Final | Evrişimli Sinir Ağları (CNN), Pooling ve ResNet | [convolutional-neural-networks](https://akdenizos.org/lec/cse-445-dl/?konu=convolutional-neural-networks) |
| 10–11 | Final | Yinelemeli Ağlar: RNN, BPTT, LSTM ve GRU | [recurrent-networks-and-lstm](https://akdenizos.org/lec/cse-445-dl/?konu=recurrent-networks-and-lstm) |
| 12–13 | Final | Dikkat Mekanizması (Self-Attention) ve Transformer Mimarisi | [attention-and-transformers](https://akdenizos.org/lec/cse-445-dl/?konu=attention-and-transformers) |
| 14 | Final | Üretici Modeller (VAE, GAN, Diffusion) ve Transfer Öğrenmesi (LoRA) | [generative-models-and-transfer-learning](https://akdenizos.org/lec/cse-445-dl/?konu=generative-models-and-transfer-learning) |

## Temel Referans Kaynakları

- Ian Goodfellow, Yoshua Bengio, Aaron Courville — *Deep Learning* (MIT Press, [deeplearningbook.org](https://www.deeplearningbook.org/))
- Aston Zhang, Zachary C. Lipton, Mu Li, Alexander J. Smola — *Dive into Deep Learning* ([d2l.ai](https://d2l.ai/))
- Christopher M. Bishop & Hugh Bishop — *Deep Learning: Foundations and Concepts* (Springer)
- Stanford CS231n — *Deep Learning for Computer Vision* ders notları

## Sık Geçen İngilizce Sınav Terimleri

| İngilizce Terim | Türkçe Karşılık / Kısa Açıklama |
|---|---|
| **Activation Function** | Aktivasyon fonksiyonu; katmanlara doğrusal olmama (non-linearity) kazandırır |
| **Backpropagation** | Geri yayılım; zincir kuralıyla kaybın tüm parametrelere göre gradyanını hesaplama |
| **Vanishing / Exploding Gradient** | Kaybolan / patlayan gradyan; derin ağlarda gradyanın aşırı küçülmesi veya büyümesi |
| **Weight Decay (L2)** | Ağırlık sönümleme; büyük ağırlıkları cezalandıran düzenlileştirme |
| **Dropout** | Eğitimde nöronları rastgele $p$ olasılıkla kapatma (inverted dropout) |
| **Batch / Layer Normalization** | Mini-batch veya tek örnek özellik ekseni boyunca aktivasyon normalizasyonu |
| **Stride & Padding** | Evrişim kaydırma adımı ve kenar dolgusu |
| **Skip / Residual Connection** | Artık bağlantı ($y = F(x) + x$); derin ağlarda gradyan akışını korur |
| **BPTT** | Backpropagation Through Time; zaman adımları boyunca geri yayılım |
| **Self-Attention** | Öz-dikkat; dizideki her token'ın diğer token'lara $Q, K, V$ üzerinden ağırlık vermesi |
| **Causal Masking** | Nedensel maskeleme; decoder'ın gelecekteki token'ları görmesini engelleme |
| **Reparameterization Trick** | VAE'de $z = \mu + \sigma \odot \epsilon$ yazarak örneklemeden gradyan geçirme |
| **Fine-Tuning / LoRA** | Ön-eğitimli ağırlıkları uyarlama / düşük rank matris güncellemesi |

## Katkı Sağlama

- Resmi syllabus PDF'i: `resources/syllabus/`
- Ders slaytları: `resources/slides/`
- Ödev / proje föyleri: `assignments/`
- Çıkmış sınav kâğıtları: `exams/archive/` (ve `exams/questions.json` kaydı)
- Haftalık öğrenci not şablonu: [`resources/notes/terms-template/week-note-template.md`](resources/notes/terms-template/week-note-template.md)
