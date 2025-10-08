# desafio-instancia-azure
# 💾 Desafio Azure SQL - DIO

## 🎯 Objetivo
Este repositório foi criado como parte do desafio **“Configurando uma Instância de Banco de Dados no Microsoft Azure”**.  
O objetivo é aplicar os conceitos aprendidos em aula, documentar o processo e compartilhar o conhecimento sobre o uso do Azure e seus modelos de serviço em nuvem.

---

## 🧠 Conceitos Fundamentais

### ☁️ Modelos de Serviço em Nuvem

- **IaaS (Infraestrutura como Serviço)**  
  O usuário é responsável pela configuração do sistema operacional, armazenamento, rede e segurança.  
  Exemplo: criação de máquinas virtuais.

- **PaaS (Plataforma como Serviço)**  
  O provedor gerencia a infraestrutura e o sistema, enquanto o usuário gerencia apenas os dados e aplicações.  
  Exemplo: Banco de Dados SQL do Azure.

- **SaaS (Software como Serviço)**  
  O provedor cuida de tudo — o usuário apenas consome o serviço pronto.  
  Exemplo: Office 365, Outlook, Dynamics 365.

---

## ⚙️ Passo a Passo — Criação da Instância SQL no Azure

1. Acesse o portal do Azure: [https://portal.azure.com](https://portal.azure.com)
2. Clique em **“Criar um recurso” → “Banco de Dados SQL”**.
3. Escolha ou crie um **Grupo de Recursos**.
4. Dê um nome ao banco (ex: `banco-teste-azure`).
5. Crie um **novo servidor**:
   - Defina nome, localização, login e senha.
   - Escolha o método de autenticação (SQL ou Microsoft Entra).
6. Configure a **redundância de dados e SLA**.
7. Revise as opções e clique em **“Criar”**.
8. Após a criação, acesse o recurso e explore as opções de **consulta, firewall, backup e monitoramento**.

💡 **Dica:** use o modelo **Pay as you go** para evitar custos fixos desnecessários durante os testes.

---

## 📸 Evidências
As capturas de tela do processo de criação estão organizadas na pasta `/images`.

Exemplo:
```
/images
 ├── 01_criando_recurso.png
 ├── 02_configurando_servidor.png
 └── 03_banco_criado.png
```

---

## 💬 Dicas e Observações
- Sempre revise a **localização** do recurso para reduzir latência e custos.
- Compreenda o que é responsabilidade do usuário em cada modelo de serviço.
- Ative o **backup automático** e defina políticas de segurança adequadas.
- O **Azure fornece previsões de custo** — use-as para planejar seu ambiente.

---

## 🧾 Recursos e Referências
- [📘 Documentação oficial Azure SQL](https://learn.microsoft.com/azure/azure-sql)
- [📗 Quickstart: Criar Instância Gerenciada de SQL no Azure](https://learn.microsoft.com/azure/azure-sql/managed-instance/instance-create-quickstart)
- [📙 Guia GitHub Markdown](https://docs.github.com/en/get-started/writing-on-github)
- [📕 Formação GitHub Certification (DIO)](https://github.com/digitalinnovationone)

---

## 🏁 Conclusão
Este laboratório permitiu compreender a diferença entre os modelos de serviço na nuvem e praticar a criação de um banco de dados SQL dentro da plataforma Azure.  
A documentação aqui apresentada serve como **material de estudo e referência** para futuras implementações em projetos cloud.

---

**Autor:** [Seu Nome Aqui]  
**Data:** Outubro/2025  
**Plataforma:** [DIO - Digital Innovation One](https://www.dio.me)
