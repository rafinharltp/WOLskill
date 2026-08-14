````markdown
# ⚡ Alexa Wake-on-LAN

Integração entre **Amazon Alexa**, **AWS Lambda** e **Wake-on-LAN** para permitir que um computador seja ligado por comando de voz.

> Projeto pessoal desenvolvido para controlar o computador **PC Faelzada** através da Alexa.

---

## 🚀 O que este projeto faz?

A ideia é simples:

1. O usuário fala com a Alexa.
2. A Alexa identifica o computador como um dispositivo Smart Home.
3. A skill utiliza uma função AWS Lambda.
4. A configuração Wake-on-LAN permite acordar o computador pela rede.
5. O PC inicia sem precisar apertar fisicamente o botão de energia.

Exemplo:

> **"Alexa, ligue o PC Faelzada."**

---

## 🧩 Tecnologias

- 🎙️ Amazon Alexa
- ☁️ AWS Lambda
- 🏠 Alexa Smart Home
- 💻 Wake-on-LAN
- 🐙 GitHub
- 🟨 JavaScript / Node.js

---

## 🏗️ Arquitetura

```text
┌──────────────┐
│    Usuário   │
└──────┬───────┘
       │
       │ Comando de voz
       ▼
┌──────────────┐
│    Alexa     │
└──────┬───────┘
       │
       │ Smart Home
       ▼
┌──────────────┐
│ AWS Lambda   │
└──────┬───────┘
       │
       │ Informações WOL
       ▼
┌──────────────┐
│ Wake-on-LAN  │
└──────┬───────┘
       │
       │ Pacote mágico
       ▼
┌──────────────┐
│      PC      │
└──────────────┘
````

---

## ☁️ AWS Lambda

A função Lambda é responsável por fornecer à Alexa as informações necessárias para o dispositivo Wake-on-LAN.

A função utiliza duas variáveis de ambiente:

| Variável | Descrição                      |
| -------- | ------------------------------ |
| `Mac`    | Endereço MAC do computador     |
| `PCname` | Nome exibido para o computador |

### Exemplo

```text
Mac = 04-7C-16-B7-5B-2E
PCname = PC Faelzada
```

> ⚠️ Não coloque credenciais, chaves secretas ou informações sensíveis diretamente no código.

---

## 🎙️ Alexa Smart Home

A skill é configurada como uma **Alexa Smart Home Skill**.

Depois da configuração, o dispositivo pode ser descoberto pelo aplicativo Alexa.

No projeto utilizado, o dispositivo aparece como:

```text
PC Faelzada
```

Depois de habilitar a skill no aplicativo Alexa, execute a descoberta de dispositivos.

---

## ⚙️ Configuração da Lambda

A função deve estar configurada na região AWS utilizada pelo projeto.

### Trigger

A Lambda utiliza um trigger:

```text
Alexa Smart Home
```

O Skill ID utilizado na configuração é:

```text
amzn1.ask.skill.8f2addfe-51d2-4b0a-be45-016ccaca4e7f
```

### Variáveis de ambiente

Configure:

```text
Mac
PCname
```

---

## 💻 Wake-on-LAN

O computador precisa estar configurado para suportar Wake-on-LAN.

Dependendo da placa-mãe e da placa de rede, pode ser necessário habilitar opções como:

* Wake-on-LAN
* Wake on Magic Packet
* PCI-E Wake
* Power On By PCI-E

Também é importante verificar as configurações de energia do sistema operacional.

---

## 🧪 Teste

Depois de configurar tudo:

1. Ligue o PC normalmente.
2. Habilite a skill no aplicativo Alexa.
3. Execute a descoberta de dispositivos.
4. Desligue o computador.
5. Diga:

```text
Alexa, ligue o PC Faelzada.
```

6. Aguarde alguns segundos.

Se o Wake-on-LAN estiver configurado corretamente, o computador deverá iniciar.

---

## 📁 Estrutura do projeto

```text
wol-skill/
│
├── index.mjs
├── index.html
└── README.md
```

### `index.mjs`

Código da AWS Lambda responsável pela integração com a Alexa.

### `index.html`

Página de apresentação do projeto para o GitHub Pages.

### `README.md`

Documentação principal do projeto.

---

## 🔮 Próximos passos

Algumas melhorias planejadas:

* [ ] Adicionar comando para desligar o computador.
* [ ] Melhorar a detecção do estado ligado/desligado.
* [ ] Adicionar comandos personalizados.
* [ ] Criar documentação de instalação completa.
* [ ] Automatizar o deploy da Lambda.
* [ ] Melhorar a interface do GitHub Pages.

---

## 📚 Referência

Este projeto foi inspirado na implementação:

**Alexa Wake-on-LAN**

https://github.com/amerker/alexa-wake-on-lan

A implementação atual foi adaptada para uma configuração simplificada e personalizada.

---

## 📄 Licença

Projeto pessoal para fins de aprendizado e automação residencial.

Sinta-se livre para estudar, adaptar e melhorar a implementação.

```
```
