# CSE 445 — Deep Learning

Akdeniz University · Faculty of Engineering · Department of Computer Engineering · 4th Year (7th Semester, 6 ECTS, English)

**Etkileşimli dersler & alıştırma soru bankası:** [akdenizos.org/lec/cse-445-dl/](https://akdenizos.org/lec/cse-445-dl/)

> **Arşiv durumu:** Bu repo `CSE 445 Deep Learning` için yeni açılmıştır; resmi dönem slaytları, syllabus PDF'i ve çıkmış sınav kâğıtları henüz eklenmemiştir. Mevcut 8 etkileşimli ders ve 16 kavram kontrol sorusu, dönem materyalleri eklendikçe güncellenmek üzere standart üniversite Derin Öğrenme çekirdek müfredatına dayanır. Ders kodu `CSE 445`'in eski *Introduction to Machine Learning* arşivi için bkz. [CSE-445-Introduction-to-Machine-Learning](https://github.com/AkdenizOS/CSE-445-Introduction-to-Machine-Learning).

## Curriculum & Interactive Lessons

| # | Exam | Topic | Interactive Lesson |
|---:|---|---|---|
| 1 | Vize | Neural Networks, MLP, Activations & Loss Functions | [Yapay Sinir Ağları ve Aktivasyon Fonksiyonları](https://akdenizos.org/lec/cse-445-dl/?konu=neural-networks-and-activations) |
| 2 | Vize | Computational Graphs, Backpropagation & Initialization | [Hesaplama Grafikleri ve Geri Yayılım](https://akdenizos.org/lec/cse-445-dl/?konu=backpropagation-and-computational-graphs) |
| 3 | Vize | Optimization: SGD, Momentum, RMSProp & Adam | [Optimizasyon: SGD, Momentum ve Adam](https://akdenizos.org/lec/cse-445-dl/?konu=optimization-and-gradient-descent) |
| 4 | Vize | Regularization (L1/L2, Dropout) & Normalization (BN/LN) | [Düzenlileştirme ve Normalizasyon Teknikleri](https://akdenizos.org/lec/cse-445-dl/?konu=regularization-and-normalization) |
| 5 | Final | Convolutional Neural Networks (CNN), Pooling & ResNet | [Evrişimli Sinir Ağları (CNN)](https://akdenizos.org/lec/cse-445-dl/?konu=convolutional-neural-networks) |
| 6 | Final | Recurrent Neural Networks: RNN, BPTT, LSTM & GRU | [Yinelemeli Sinir Ağları: RNN, LSTM ve GRU](https://akdenizos.org/lec/cse-445-dl/?konu=recurrent-networks-and-lstm) |
| 7 | Final | Scaled Dot-Product Self-Attention & Transformers | [Dikkat Mekanizması ve Transformer Mimarisi](https://akdenizos.org/lec/cse-445-dl/?konu=attention-and-transformers) |
| 8 | Final | Generative Models (VAE, GAN, Diffusion) & Transfer Learning | [Üretici Modeller ve Transfer Öğrenmesi](https://akdenizos.org/lec/cse-445-dl/?konu=generative-models-and-transfer-learning) |

- **Kavram Kontrol Soru Bankası (16 alıştırma sorusu):** [akdenizos.org/lec/cse-445-dl/?sorular#alistirma](https://akdenizos.org/lec/cse-445-dl/?sorular#alistirma)
- **Karışık Test & Tekrar Kuyruğu:** [akdenizos.org/lec/cse-445-dl/?pratik=mixed](https://akdenizos.org/lec/cse-445-dl/?pratik=mixed)

## Layout (AkdenizOS Course Standard v2)

```text
README.md          This page
course-info.md     Course overview, weekly plan, reference texts, and glossary
course.json        Manifest for akdenizos.org/lec/cse-445-dl/
search.json        Auto-generated search index
lessons/           8 interactive HTML lessons (4 Midterm, 4 Final) with 7 live JS steppers
exams/             questions.json (16 practice MCQs), README.md, and archive/ for future past exams
assignments/       Future homeworks, labs, and projects
resources/         books/, syllabus/, and notes/terms-template/ (preserved cohort note templates)
```

## Contributing

Resmi syllabus PDF'ini `resources/syllabus/`, ders slaytlarını `resources/slides/`, ödev/proje föylerini `assignments/` ve çıkmış sınav kâğıtlarını `exams/archive/` altına ekleyip PR açabilirsin.
