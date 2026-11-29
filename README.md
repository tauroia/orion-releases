# Tauro ORION — Lançamentos Oficiais

Repositório oficial de distribuição dos instaladores e pacotes de atualização assinados do **Tauro ORION**, assistente de voz para **Windows 10 e Windows 11 (64 bits)**.

- **Site oficial:** [https://tauroia.com.br](https://tauroia.com.br)
- **Download mais recente:** [Tauro_ORION_Instalador.exe](https://github.com/tauroia/orion-releases/releases/latest/download/Tauro_ORION_Instalador.exe)
- **Política de Privacidade e Termos:** disponíveis em [tauroia.com.br](https://tauroia.com.br)

> Este repositório público contém exclusivamente artefatos de lançamento (`Tauro_ORION_Instalador.exe`, `manifest.json` e `manifest.json.sig`). Nenhum código-fonte é hospedado aqui.

---

## Requisitos mínimos

- **Sistema operacional:** Windows 10 ou Windows 11 (64 bits).
- **Memória RAM:** 16 GB testados (ainda não validado em máquinas com menos de 16 GB).
- **Processador:** x64 (funciona mesmo em CPUs sem AVX2, usando modelo de transcrição leve `base` na CPU).
- **Placa de vídeo:** não é obrigatória; placas NVIDIA com CUDA aceleram a transcrição local automaticamente.
- **Microfone:** recomendado para ativação por voz e ditado (também funciona por digitação via Spotlight no HUD).

---

## Como conferir a integridade (SHA-256) e a assinatura

Antes de executar o instalador, confira sempre se o arquivo veio de uma release oficial deste repositório:

### 1. Conferir o hash SHA-256 do instalador

No PowerShell (na pasta onde você salvou o arquivo):

```powershell
Get-FileHash .\Tauro_ORION_Instalador.exe -Algorithm SHA256
```

Compare o valor exibido com o SHA-256 oficial publicado nas notas da release (ou na página **Aviso do Windows** do site [tauroia.com.br](https://tauroia.com.br)).

### 2. Conferir a assinatura digital / manifesto

- **Quando publicado com certificado Authenticode:** confira se a assinatura do instalador é válida no Windows via PowerShell:
  ```powershell
  Get-AuthenticodeSignature .\Tauro_ORION_Instalador.exe
  ```
  O campo `Status` deve retornar `Valid`. *(Em builds beta sem certificado de editor, o Windows SmartScreen exibe aviso de editor desconhecido — confira o SHA-256 acima antes de clicar em "Executar assim mesmo".)*
- **Atualizações do aplicativo:** cada `manifest.json` de atualização é acompanhado de `manifest.json.sig` (assinatura criptográfica verificada automaticamente pelo cliente com a chave pública oficial antes de baixar ou aplicar qualquer pacote).

---

## Suporte

Precisa de ajuda, quer enviar sugestões ou relatar um problema?

- **E-mail de suporte:** [suporte@tauroia.com.br](mailto:suporte@tauroia.com.br)
- **Prazo de resposta:** até **6 horas** em dias úteis e até **12 horas** em fins de semana e feriados.
- **Diagnóstico rápido:** use **Enviar diagnóstico ao suporte** dentro da Central de Controle do ORION (gera apenas registros técnicos sanitizados, sem chaves de API nem histórico pessoal).
