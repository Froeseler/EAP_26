# 🚒 EAP 2026 — Sistema de Treinamento

<p align="center">
  Plataforma web para treinamento do Exame de Aptidão Profissional (EAP) 2026 do CBMMG.
</p>

---

# 📚 Sobre o Projeto

Sistema desenvolvido em HTML, CSS e JavaScript puro para auxiliar nos estudos do EAP 2026, com foco em:

- questões de Certo ou Errado;
- localização rápida do conteúdo por volume;
- estudo com consulta bibliográfica;
- simulados objetivos;
- controle de tempo e desempenho.

O projeto foi pensado para funcionar de forma leve, simples e compatível com GitHub Pages.

---

# ✨ Funcionalidades

## ✅ Banco de Questões

- Questões organizadas em arquivos JSON
- Estrutura modular por volume
- Fácil manutenção e expansão

---

## ✅ Sistema de Simulado

- 40 questões aleatórias
- Cronômetro oficial de 240 minutos
- Tempo individual por questão
- Controle de acertos
- Nota automática
- Encerramento manual do teste

---

## ✅ Sistema de Consulta

O usuário precisa identificar:

- se a questão é Certo ou Errado;
- em qual volume está o conteúdo.

Isso estimula:

- memorização estrutural;
- navegação rápida no material;
- estudo orientado para prova com consulta.

---

# 🧠 Estrutura das Questões

Cada questão segue o padrão:

```json
{
    "id": 3267001,
    "volume": "Volume 5",
    "topico": "Prevenção a Afogamentos",
    "pergunta": "O uso de álcool está associado a grande parte dos casos de afogamento.",
    "resposta": true,
    "explicacao": "O manual aponta associação frequente entre álcool e afogamentos."
}