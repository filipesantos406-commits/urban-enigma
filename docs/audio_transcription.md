# Adicionando Transcrição de Áudio

Este documento descreve como incorporar um recurso de transcrição de áudio ao projeto.

## Pré-requisitos
- Python 3.10+
- Biblioteca [OpenAI Whisper](https://github.com/openai/whisper) ou outra solução de transcrição.
- [FFmpeg](https://ffmpeg.org/) instalado e acessível na linha de comando.

## Instalação
1. Instale as dependências:
   ```bash
   pip install openai-whisper
   ```
2. Verifique a instalação do FFmpeg:
   ```bash
   ffmpeg -version
   ```

## Uso Básico
1. Execute o comando de transcrição:
   ```bash
   whisper audio.mp3 --model small
   ```
   O comando acima gera um arquivo `.txt` com o texto transcrito.

2. Consulte a documentação da biblioteca para opções de idioma, modelo e formato de saída.

## Boas Práticas
- Utilize arquivos de áudio em boa qualidade (WAV ou MP3).
- Armazene as transcrições em formatos simples como `.txt` ou `.json` para facilitar versionamento.
- Revise manualmente trechos sensíveis para garantir precisão.
