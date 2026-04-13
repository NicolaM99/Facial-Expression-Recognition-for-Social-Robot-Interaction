# 🤖 Facial Expression Recognition for Social Robot Interaction

> Tesi di Laurea Triennale in Informatica  
> Università degli Studi di Bari Aldo Moro — A.A. 2023/2024

**Laureando:** Nicola Mastromarino  
**Relatore:** Prof.ssa Berardina De Carolis  
**Correlatore:** Dott. Giuseppe Palestra  
**Dipartimento di Informatica**

---

## 📌 Abstract

Questo progetto esplora l'utilizzo di sistemi di visione artificiale per il riconoscimento delle espressioni facciali (FER) in contesti di interazione tra esseri umani e social robot, con particolare attenzione agli ambienti non controllati (*in the wild*). Il lavoro si basa su una revisione sistematica della letteratura e sulla sperimentazione con il modello **Residual Masking Network (RMN)**, valutato su più dataset e integrato tramite una **REST API** per l'uso in tempo reale.

---

## 🎯 Obiettivi

- Analizzare lo stato dell'arte dei metodi FER per social robot in ambienti non controllati
- Valutare l'impatto delle variazioni ambientali (illuminazione, angolazione, occlusione) sulle performance
- Riprodurre e confrontare architetture di deep learning per FER
- Sviluppare un microservizio REST API per l'integrazione con robot sociali

---

## 🧠 Metodo

### Revisione sistematica della letteratura
Utilizzo dei framework **PICO** e **SPIDER** per strutturare le domande di ricerca:
- Quali metodi FER hanno successo su robot in ambiente *wild*?
- Come influiscono variazioni ambientali sulle performance?

### Pipeline FER
```
Acquisizione Immagine → Preprocessing → Estrazione Features → Classificazione → Output / Integrazione
```

Le **7 emozioni riconosciute**: Angry · Disgust · Fear · Happy · Neutral · Sad · Surprise

---

## 🏗️ Architettura

Il modello principale è la **Residual Masking Network (RMN)**:

> Pham Luan, The Huynh Vu, and Tuan Anh Tran. *"Facial Expression Recognition using Residual Masking Network"*. ICPR, 2020.

RMN combina meccanismi di masking residuale con layer convoluzionali profondi per gestire le sfide tipiche degli ambienti non controllati.

---

## 📊 Dataset

| Dataset | Descrizione | Dimensione |
|---|---|---|
| **FER2013** | Immagini in scala di grigi, benchmark standard | 35.887 immagini |
| **AffectNet** | Alta variabilità: illuminazione, angolazione, occlusioni | ~450.000 immagini |
| **VEMO** | Diverse risoluzioni, dataset eterogeneo | 36.470 immagini |

---

## 📈 Risultati Sperimentali

### Confronto architetture su FER2013

| Modello | Accuratezza (%) |
|---|---|
| VGG19 | 70.80 |
| EfficientNet_b2b | 70.80 |
| Googlenet | 71.97 |
| Resnet34 | 72.42 |
| Inception_v3 | 72.72 |
| Bam_Resnet50 | 73.14 |
| Densenet121 | 73.16 |
| Resnet152 | 73.22 |
| Cbam_Resnet50 | 73.39 |
| **ResMaskingNet** | **74.14** |
| **ResMaskingNet + 6CNN** | **76.82** |

### Risultati su VEMO (modelli riprodotti)

| Modello | Accuratezza (%) |
|---|---|
| ResAttNet56 | 60.82 |
| ResNet18 | 63.94 |
| ResNet34 | 64.84 |
| **ResMaskingNet** | **65.95** |

### Metriche RMN su AffectNet

| Metrica | Valore |
|---|---|
| Accuracy | 0.572 |
| Precision | 0.596 |
| Recall | 0.572 |
| Cohen's K | 0.501 |
| F1-Score | 0.571 |

---

## 🌐 Microservizio REST API

È stato sviluppato un microservizio REST che consente ai robot sociali di inviare immagini per l'analisi delle emozioni:

- **Integrazione semplice** tramite endpoint HTTP
- **Elaborazione in tempo reale** con latenze adatte all'uso pratico
- **Risposta immediata** per permettere ai robot di reagire alle emozioni rilevate

---

## 🛠️ Stack Tecnologico

| Strumento | Utilizzo |
|---|---|
| **Python** | Linguaggio principale |
| **PyTorch** | Framework deep learning |
| **OpenCV** | Preprocessing immagini e video |
| **Mendeley** | Gestione referenze bibliografiche |
| **Google Scholar** | Ricerca letteratura accademica |

---

## ⚠️ Limitazioni

- Sfide hardware per il deployment su robot fisici
- Performance ridotte in ambienti altamente non controllati
- Bias nei dataset di training
- Necessità di ulteriori ottimizzazioni per la generalizzazione

---

## 🔮 Prospettive Future

- Deployment diretto su piattaforme di social robot (es. NAO, Pepper)
- Espansione verso applicazioni mobile e interattive
- Fine-tuning su dataset specifici per contesti clinici ed educativi
- Riduzione del bias tramite dataset più bilanciati e diversificati

---

## 📚 Riferimenti Principali

- Pham Luan et al. *"Facial Expression Recognition using Residual Masking Network"*. ICPR, 2020.
- FER2013 Dataset — Kaggle
- AffectNet Dataset — Mollahosseini et al., 2019

---

## 📄 Licenza

Progetto accademico — Università degli Studi di Bari Aldo Moro, 2024.
