# Text-to-SQL LLM Projesi

Bu proje, doğal dil sorularını SQL sorgularına dönüştürmek için bir dil modeli eğitimini içermektedir.

## 📋 Proje Hakkında

Bu projede **Spider** veri seti kullanılarak bir Text-to-SQL modeli geliştirilmiştir. Model, kullanıcıların doğal dilde sorduğu soruları SQL sorgularına çevirebilir.

### Kullanılan Teknolojiler

- **Model**: Qwen/Qwen2.5-Coder-1.5B-Instruct
- **Fine-tuning Yöntemi**: LoRA (Low-Rank Adaptation)
- **Veri Seti**: Spider Dataset (Text-to-SQL benchmark)
- **Kütüphaneler**:
  - Transformers 4.43.3
  - PEFT 0.12.0
  - Accelerate 0.33.0
  - Gradio (interaktif arayüz için)
  - PyTorch

## 🚀 Kurulum

### Gerekli Kütüphanelerin Yüklenmesi

```bash
pip install -U datasets huggingface_hub
pip install transformers==4.43.3 peft==0.12.0 accelerate==0.33.0
pip install gradio scikit-learn
pip install python-Levenshtein
```

## 💾 Veri Seti

Proje iki veri seti kullanmaktadır:

1. **Spider Dataset**: Doğal dil soruları ve karşılık gelen SQL sorguları
   - Training: 7,000 örnek
   - Validation: 1,034 örnek

2. **Spider Schema Dataset**: Veritabanı şemalarını içerir
   - 166 farklı veritabanı şeması

## 🎯 Model Eğitimi

### Eğitim Parametreleri

- **Batch Size**: 2 (per device)
- **Gradient Accumulation Steps**: 8 (efektif batch size: 16)
- **Learning Rate**: 2e-4
- **Epochs**: 1
- **Precision**: bfloat16
- **LoRA Parametreleri**:
  - r: 8
  - alpha: 16
  - dropout: 0.05

### LoRA Modül Hedefleri

Model şu modüller üzerinde fine-tune edilmiştir:
- q_proj, k_proj, v_proj, o_proj
- gate_proj, up_proj, down_proj

Bu yapılandırma ile **%0.59** oranında eğitilebilir parametre kullanılmıştır (9.2M / 1.55B).

## 📊 Performans

Model eğitimi sırasında:
- **İlk Step Loss**: 0.69
- **Son Step Loss**: 0.08
- **Train Loss (Ortalama)**: 0.253

Perplexity değerleri eğitim boyunca düşmüştür, bu da modelin öğrenme sürecinin başarılı olduğunu gösterir.

## 🖥️ Kullanım

### Model Çıkarımı

```python
def generate_sql(question, db_id):
    prompt = build_prompt(question, db_id)
    inputs = tokenizer(prompt, return_tensors="pt", truncation=True, max_length=1024).to(device)
    
    with torch.no_grad():
        outputs = model.generate(**inputs, max_new_tokens=160, do_sample=False)
    
    result = tokenizer.decode(outputs[0], skip_special_tokens=True)
    return result.split("### SQL:")[-1].strip()
```

### Gradio Arayüzü

Proje, kullanıcı dostu bir Gradio arayüzü içermektedir. Arayüzde:
- Doğal dil sorusu girebilirsiniz
- Veritabanı seçebilirsiniz
- Veritabanı şemasını görüntüleyebilirsiniz
- Üretilen SQL sorgusunu görebilirsiniz

## 📁 Dosya Yapısı

```
.
├── llm_projesi.ipynb        # Ana notebook dosyası
├── finetuned_lora/          # Eğitilmiş model ağırlıkları
├── outputs/                 # Eğitim çıktıları
└── README.md               # Bu dosya
```

## 🔍 Örnek Kullanım

**Soru**: "How many singers do we have?"

**Veritabanı**: concert_singer

**Üretilen SQL**:
```sql
SELECT count(*) FROM singer
```

## 📈 Değerlendirme Metrikleri

Model değerlendirmesinde şu metrikler kullanılabilir:
- Edit Distance (Levenshtein)
- Exact Match Accuracy
- Execution Accuracy

## ⚙️ Teknik Detaylar

### Prompt Formatı

```
You are a Text-to-SQL expert. Convert the question to a SQL query.

### Database schema:
[schema bilgisi]

### Question:
[kullanıcı sorusu]

### SQL:
[model çıktısı]
```

### Optimization Stratejileri

- Schema bilgisi maksimum 2000 karakter ile sınırlandırılmıştır
- Prompt maksimum 1024 token uzunluğundadır
- Padding "max_length" stratejisi ile uygulanmıştır

## 🎓 Akademik Bilgi

Bu proje, **YZM423** dersi kapsamında geliştirilmiştir.

**Öğrenci No**: 220212004

## 📝 Notlar

- Model CPU'da da çalışabilir ancak GPU önerilir
- Eğitim yaklaşık 3 dakika sürmüştür (GPU üzerinde)
- Model şuan Hugging Face üzerinde paylaşılmamıştır ancak `finetuned_lora/` klasöründen yüklenebilir

## 🤝 Katkıda Bulunma

Proje geliştirmelerini önermek veya hata bildirmek için issue açabilirsiniz.

## 📚 Referanslar

- [Spider Dataset](https://yale-lily.github.io/spider)
- [Qwen2.5-Coder](https://huggingface.co/Qwen/Qwen2.5-Coder-1.5B-Instruct)
- [LoRA: Low-Rank Adaptation](https://arxiv.org/abs/2106.09685)
- [Transformers Library](https://huggingface.co/docs/transformers)

---

*Son Güncelleme: 2024*
