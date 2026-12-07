# 🤖 n8n Job Alerts AI

Pipeline de automação local em **Docker** que monitora alertas de vagas de emprego por e-mail, utiliza **Google Gemini** para filtrar oportunidades relevantes de acordo com critérios personalizados e envia apenas as vagas qualificadas automaticamente para um grupo no **WhatsApp** via **Evolution API**.

---

## 🎯 Problema que resolve
Alertas de plataformas como Indeed e Jooble costumam gerar muito ruído (vagas fora do perfil, outras cidades ou sem alinhamento com a área). Esta automação lê os e-mails recebidos, aplica inteligência artificial para avaliar cada vaga e entrega um resumo limpo e direto no WhatsApp.

---

## ⚙️ Arquitetura do Fluxo

    [Gmail (Indeed / Jooble)]
              │
              ▼
         [n8n Trigger]
              │
              ▼
     [Google Gemini (Filtro IA)] ──► Descarta vagas fora do perfil
              │
              ▼ (Vaga aprovada)
       [If + JavaScript Node] ──► Formata a mensagem e extrai os dados
              │
              ▼
        [HTTP Request] ──► [Evolution API] ──► [Grupo no WhatsApp]

*Manutenção automática:* Um script no **Google Apps Script** roda mensalmente para mover e-mails lidos com mais de 30 dias para a lixeira, mantendo a caixa de entrada limpa.

---

## 🛠️ Tecnologias Utilizadas

* **Orquestração:** [n8n](https://n8n.io/)
* **Inteligência Artificial:** Google Gemini API
* **Integração WhatsApp:** [Evolution API](https://github.com/EvolutionAPI/evolution-api)
* **Infraestrutura:** Docker & Docker Compose
* **Banco de Dados & Cache:** PostgreSQL e Redis
* **Limpeza de E-mails:** Google Apps Script

---

## 🚀 Como funciona o filtro
1. **Captura:** Uma conta Gmail dedicada recebe alertas de plataformas de vagas.
2. **Análise com IA:** O n8n envia o conteúdo da vaga para o Gemini avaliar cargo, modelo de trabalho (remoto/híbrido/presencial), localização e faixa salarial.
3. **Validação e Formatação:** Um nó `If` barra o que não passou no filtro e um nó em `JavaScript` organiza o texto com título, resumo e link.
4. **Disparo:** Uma requisição HTTP envia a mensagem formatada para a instância conectada na Evolution API.

---

## 🔒 Segurança
Por motivos de privacidade e segurança, este repositório não contém credenciais, chaves de API, números de telefone ou IDs de grupos do WhatsApp. Todas as variáveis sensíveis devem ser configuradas localmente via arquivo `.env`.

---

## Demonstração segura (sem credenciais)

O [workflow de exemplo](examples/job-alerts-demo.json) é uma versão didática e independente da automação descrita acima. Ele utiliza três vagas fictícias, aplica um filtro determinístico e prepara a mensagem de duas oportunidades. Não contém nós de e-mail, Gemini ou envio de WhatsApp, e não executa chamadas externas.

1. Importe o JSON no n8n (Import from File).
2. Execute manualmente o workflow.
3. Inspecione a saída do nó **Filtrar vagas fictícias**.

A demonstração não é uma exportação da automação privada nem substitui o filtro por IA. A importação e execução em uma instância real do n8n ainda precisam ser verificadas.

## 📸 Preview do Fluxo
<img width="1591" height="812" alt="image" src="https://github.com/user-attachments/assets/e62fb32e-a438-49e8-8a3a-887bbb4121be" />
