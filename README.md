# 🌐 Portfólio Cloud Engineer — Rodrigo Nicacio

> Site de portfólio pessoal hospedado 100% na AWS com S3 + CloudFront

🔗 **Acesso ao site:** https://dzdxiiplh66g0.cloudfront.net

![AWS](https://img.shields.io/badge/AWS-S3%20%2B%20CloudFront-orange?logo=amazon-aws)
![Status](https://img.shields.io/badge/status-online-brightgreen)
![HTML](https://img.shields.io/badge/HTML5-CSS3-blue)

---

## 📋 Sobre o Projeto

Site estático de portfólio profissional hospedado na AWS, utilizando **Amazon S3** como origem
e **Amazon CloudFront** como CDN global para entrega rápida, segura e com HTTPS em qualquer
parte do mundo.

O projeto foi desenvolvido do zero como forma prática de aplicar os conhecimentos adquiridos
na certificação **AWS Certified Cloud Practitioner**.

---

## 🏗️ Arquitetura

```
Usuário → CloudFront (CDN + HTTPS) → S3 Bucket (origem)
```

> Diagrama completo disponível em `docs/architecture.png`

| Serviço           | Função                                              |
|-------------------|-----------------------------------------------------|
| Amazon S3         | Armazenamento e hospedagem do site estático         |
| Amazon CloudFront | CDN global, HTTPS, cache e baixa latência           |

---

## 🚀 Tecnologias Utilizadas

- HTML5 / CSS3 / JavaScript
- Amazon S3 — Static Website Hosting
- Amazon CloudFront — CDN + HTTPS
- AWS CLI — Deploy via terminal

---

## ⚙️ Como Fazer o Deploy

### Pré-requisitos
- AWS CLI instalado e configurado (`aws configure`)
- Bucket S3 criado com hospedagem estática habilitada
- Distribuição CloudFront apontando para o bucket S3

### Upload do site

```bash
# Enviar o arquivo para o S3
aws s3 cp index.html s3://SEU-BUCKET-NAME/

# Invalidar o cache do CloudFront após atualização
aws cloudfront create-invalidation \
  --distribution-id SEU-DISTRIBUTION-ID \
  --paths "/*"
```

---

## 💰 Custo Estimado

| Serviço        | Custo aproximado       |
|----------------|------------------------|
| Amazon S3      | ~$0,00 (Free Tier)     |
| CloudFront     | ~$0,50/mês             |
| **Total**      | **~$0,50/mês**         |

> Dentro do Free Tier da AWS para novos usuários, o custo pode ser $0,00 nos primeiros 12 meses.

---

## 📚 O que Aprendi

- Hospedar sites estáticos com S3 é mais barato e escalável do que um servidor tradicional
- CloudFront reduz a latência global e adiciona HTTPS de forma gratuita via ACM
- Invalidação de cache é necessária após cada atualização do site
- Boas práticas de bucket policy para acesso público controlado

---

## 📜 Certificações

| Certificação                        | Emissor           |
|-------------------------------------|-------------------|
| AWS Certified Cloud Practitioner    | Amazon Web Services |
| FinOps Certified Practitioner       | FinOps Foundation |

---

## 👤 Autor

**Rodrigo Nicacio**  
Cloud Engineer | AWS | FinOps  
🔗 [LinkedIn](https://www.linkedin.com/in/rodrigonicacio)  
🏅 [Credly — AWS](https://www.credly.com/badges/d4e71c0e-4110-41aa-be5e-e937677df9fa/public_url)  
🏅 [Credly — FinOps](https://www.credly.com/badges/f7261630-e4b5-435d-b6ad-1c6b1861089c/public_url)
