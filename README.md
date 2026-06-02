<div align="center">
  <div align="center" style="display: flex; justify-content: center; align-items: center; gap: 30px;">
  <img src="https://ik.imagekit.io/38cojzdyt/papamike.png?updatedAt=1778787087249" alt="Logo Colégio Papa Mike" height="150"/>
</div>

# 🌍 Papa Mike | Gestão de Rifas & Sorteios 2026
  
  **Experiência digital premium na palma da mão.** <br>
  Plataforma completa para gestão de rifas, controle de vendas em tempo real, geração de material de marketing e execução cinematográfica de sorteios.

  ![Next.js](https://img.shields.io/badge/Next.js_14-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
  ![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
  ![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
  ![Supabase](https://img.shields.io/badge/Supabase-181818?style=for-the-badge&logo=supabase&logoColor=3ECF8E)
  ![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

</div>

---

## 📖 Visão Geral

O sistema **Papa Mike | Rifas** foi projetado do zero para eliminar o controle manual em planilhas na organização de rifas de médio e grande porte (500+ números). Unificamos o controle de estoque de números com uma experiência de usuário (UX) de alto nível. 

O foco central é a transparência, o engajamento e a automação: desde o Ponto de Venda (PDV) rápido, passando pelo Dashboard com Ranking de Maiores Compradores, até culminar em um "Modo Telão" imersivo para a revelação dos ganhadores.

---

## ✨ Funcionalidades Principais

### 🛒 Ponto de Venda (PDV) e Gestão
- **Venda Fluida:** Sistema de reserva e confirmação de pagamento com baixa instantânea no banco de dados.
- **Gestão de Participantes:** Associação automática de números a perfis de usuários com avatares e histórico.

### 📊 Dashboard & Gatilhos de Prova Social
- **Timeline em Tempo Real:** Acompanhamento ao vivo de todas as movimentações de reserva e compra através de WebSockets.
- **Ranking Top 10:** Gamificação das vendas com pódio dinâmico mostrando os maiores compradores da campanha.

### 📸 Estúdio de Marketing Integrado
- **Exportação Nativa:** Módulo interno que "fotografa" a tabela de números e o Ranking, gerando artes em alta resolução (1080x1920) prontas para os Stories do Instagram.
- **Sem Dependência Externa:** Fim da necessidade de passar os números para o Photoshop ou Canva. O sistema renderiza o design atualizado em 1 clique.

### 🏆 Motor de Sorteio Cinematográfico (Modo Telão)
- **RNG Seguro:** Sorteio baseado em algoritmos pseudoaleatórios justos, considerando apenas bilhetes com status `sold`.
- **Prevenção de Duplicidade:** Cruzamento de dados automático para garantir que bilhetes já premiados sejam removidos da urna nas rodadas subsequentes.
- **Experiência Imersiva:** Modo Fullscreen para apresentação em auditórios, com contagem regressiva, roleta de avatares com efeito *Matrix Radar*, e explosão renderizada de fogos de artifício na revelação.

---

## 🛠️ Arquitetura Técnica

Construído sob uma arquitetura serverless moderna, garantindo que não haja custos de ociosidade com servidores, mantendo alta performance e disponibilidade:

* **Framework Core:** [Next.js 14 (App Router)](https://nextjs.org/)
* **Backend & Realtime DB:** [Supabase](https://supabase.com/) (PostgreSQL + RLS)
* **Hosting & Edge Computing:** [Vercel](https://vercel.com/)
* **Engenharia de Imagens:** `html-to-image` (Renderização de DOM para PNG sem gargalos no servidor).
* **Animações Gráficas:** `canvas-confetti` (Renderização via GPU para evitar travamentos no browser).
* **Design System:** [Tailwind CSS](https://tailwindcss.com/) + UI Components.

---

## 🔐 Segurança & Persistência
- **Autenticação Blindada:** Acesso restrito ao painel operacional via credenciais criptografadas.
- **Proteção contra Sobrescrita:** Ações de reserva e compra validam a integridade atômica da linha no banco, impedindo que duas operadoras vendam o mesmo bilhete simultaneamente.
- **Auditoria Automática:** Todo sorteio executado salva imediatamente um `draw_code` com carimbo de tempo, vinculando o participante vencedor no banco de dados oficial.

---
<div align="center">
  <p><i>Desenvolvido com excelência por <b>PASM LTDA</b>.</i></p>
</div>
