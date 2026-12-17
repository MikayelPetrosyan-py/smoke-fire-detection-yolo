# Ծխի և կրակի հայտնաբերում YOLO11n-ով

Համակարգչային տեսողության նախագիծ, որը fine-tuned YOLO11n մոդելով պատկերներում հայտնաբերում է **ծուխ** և **կրակ**։ Notebook-ը ներկայացնում է տվյալների ստուգումը, YOLO նշումների մաքրումը, ուսուցման փորձը և կանխատեսումների համեմատությունը ground-truth bounding box-երի հետ։

[English README](README.md)

## Հայտնաբերման օրինակներ

![YOLO մոդելի ծխի և կրակի հայտնաբերման օրինակներ](assets/prediction-grid.png)

| Ground truth և մոդելի կանխատեսում | Այլ test օրինակներ |
|---|---|
| ![Ground truth-ի և կանխատեսման համեմատություն](assets/ground-truth-vs-prediction.png) | ![Ground truth-ի և կանխատեսումների ինը համեմատություն](assets/multiple-ground-truth-vs-predictions.png) |

## Տվյալաշար

Օգտագործվել է [Kaggle-ի Smoke and Fire Detection Cleaned Dataset-ը](https://www.kaggle.com/datasets/miqayelpetrosyann/smoke-and-fire-detection-cleaned-dataset)։

| Բաժին | Նկարների քանակ |
|---|---:|
| Ուսուցում | 14,122 |
| Վավերացում | 3,099 |
| Թեստ | 4,306 |
| **Ընդամենը** | **21,527** |

Դասերն են smoke և fire։ Տվյալաշարի նկարները GitHub-ում չեն ներառվում, քանի որ տեղային տվյալաշարը մոտ 3 ԳԲ է։ Ներբեռնեք այն Kaggle-ից և դասավորեք հետևյալ ձևով.

~~~text
data/
├── train/
│   ├── images/
│   └── labels/
├── val/
│   ├── images/
│   └── labels/
└── test/
    ├── images/
    └── labels/
~~~

Notebook-ը ստուգում է նկարների և նշումների համապատասխանությունը, դասերի ID-ները, նորմավորված box-երի կոորդինատները, դատարկ label ֆայլերը, վնասված նկարներն ու train/validation/test բաժինների կրկնօրինակները։ Սկզբնական label-ները պահուստավորելուց հետո ուղղում է պատկերի եզրերից փոքր չափով դուրս եկող box-երը։ Սկզբնական notebook-ի արդյունքներում բացակայող label-ներ, նկարներ, սխալ նշումներ, վնասված նկարներ կամ բաժինների միջև կրկնօրինակ խմբեր չեն հայտնաբերվել։

## Մոդել և ուսուցում

Notebook-ը բեռնում է նախապես ուսուցված **YOLO11n** մոդելը և պարունակում է CPU quick-trial ուսուցման քայլ՝ առավելագույնը 10 epoch և ուսուցման տվյալների 1%-ով։ Նախագծի պանակում գտնված best.pt checkpoint-ը ներառված է։

Առանձին տեղային run-ի կարգավորումներում գրանցված է 20 epoch, ամբողջ տվյալաշար, CPU, 416 չափի նկարներ և batch size 8։ Այդ run-ի պանակում metrics CSV կամ վերջնական checkpoint չկար, հետևաբար այստեղ թվային precision, recall կամ mAP գնահատական չի ներկայացվում։ Նկարները որակական օրինակներ են, ոչ թե benchmark։

## Notebook-ի գործարկում

1. Ստեղծեք և ակտիվացրեք Python միջավայր։
2. Տեղադրեք կախվածությունները pip install -r requirements.txt հրամանով։
3. Կարգավորեք Kaggle CLI-ն և ներբեռնեք տվյալաշարը հետևյալ հրամանով։ Եթե ֆայլերը ներբեռնվեն ենթապանակի մեջ, տեղափոխեք train, val, test պանակները data/-ի տակ։
~~~shell
kaggle datasets download -d miqayelpetrosyann/smoke-and-fire-detection-cleaned-dataset --unzip -p data
~~~

4. Repository-ի root պանակից գործարկեք Jupyter-ը և բացեք smoke_fire_detection.ipynb։

Notebook-ը տեղային data/ պանակից ստեղծում է համակարգչին համապատասխան data_local.yaml ֆայլը։ Repository-ում ներառված data.yaml-ը տեղափոխելի օրինակային կարգավորում է։

Պահված մոդելը Python-ում օգտագործելու համար.

~~~python
from ultralytics import YOLO

model = YOLO("weights/best.pt")
results = model.predict("path/to/image.jpg", conf=0.25)
~~~

## Repository-ի բովանդակությունը

- smoke_fire_detection.ipynb — տվյալների ուսումնասիրություն, նշումների ստուգում և մաքրում, YOLO11n quick trial և կանխատեսումների համեմատություն։
- weights/best.pt — տեղային նախագծից վերցված ուսուցված checkpoint-ը։
- assets/ — կանխատեսումների և ground-truth համեմատության նկարները։
- data.yaml — տեղափոխելի YOLO տվյալաշարի կարգավորում։

Սա համակարգչային տեսողության ցուցադրական նախագիծ է, ոչ թե վավերացված հրդեհային ահազանգման համակարգ կամ արտակարգ արձագանքման միջոցի փոխարինող։ Տվյալաշարը կամ մոդելը կրկին օգտագործելիս հետևեք դրանց պայմաններին։