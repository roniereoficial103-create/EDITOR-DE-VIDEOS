# Editor de Vídeo Autônomo 🎬

Editor de vídeo que trabalha sozinho no estilo do **Daniell Santtos**
([@roniereooficial](https://www.instagram.com/roniereooficial)):
você entrega o vídeo bruto e ele devolve o vídeo editado.

## O que ele faz

1. **Transcreve a fala** com Whisper, palavra por palavra, com os tempos.
2. **Legendas curtas sincronizadas** — branco bold, sombra suave, pop-in,
   sem caixa preta, acompanhando o ritmo da fala.
3. **Plaquinhas de nome com motion** — quando um nome configurado é falado,
   entra a plaquinha (barrinha de cor + nome) com slide-in e overshoot
   (easeOutBack), alternando os lados e sem cobrir o rosto.
4. **Punch-ins de câmera** suaves em intervalos regulares.
5. **Fecho com a marca** nos últimos segundos do vídeo.

O estilo nasceu da edição do vídeo da BMW na Mikael AutoCar e das referências
de motion que o Daniell estuda — ver [`estilo.md`](estilo.md).

## Como usar

Requer `ffmpeg`/`ffprobe` no PATH e Python 3.10+.

```bash
pip install -r requirements.txt

# edição completa, com plaquinhas e fecho de marca
python3 editor.py video.mp4 --names Felipe,Sérgio --brand "MIKAEL AUTOCAR"

# outra cor de barrinha, arquivo de saída próprio
python3 editor.py video.mp4 --names Felipe --accent FF2D55 -o saida.mp4

# sem punch-ins, modelo de transcrição menor (mais rápido)
python3 editor.py video.mp4 --no-punch --model base
```

| Opção | O que faz |
|---|---|
| `--names` | Nomes que ganham plaquinha quando falados (separados por vírgula) |
| `--brand` | Nome da marca exibido no fecho |
| `--accent` | Cor da barrinha em hex (padrão: `00A9CE`) |
| `--model` | Modelo Whisper: `tiny`, `base`, `small`, `medium` |
| `--language` | Idioma da fala (padrão: `pt`) |
| `--no-punch` | Desliga os punch-ins |
| `-o` | Arquivo de saída |

## Como funciona por dentro

```
vídeo bruto
  → ffmpeg extrai o áudio
  → faster-whisper transcreve (tempo por palavra)
  → legendas .ass em blocos curtos sincronizados
  → nomes detectados viram sequências PNG (Pillow) com motion easeOutBack
  → ffmpeg compõe: punch-in + plaquinhas + legendas queimadas
  → vídeo editado (.mp4, H.264 + AAC)
```

## Próximos passos

- [ ] Cortes automáticos de silêncio
- [ ] Versão vertical (9:16) para Reels com fundo desfocado
- [ ] PiP com borda grossa quando houver B-roll
- [ ] Palavra-chave gigante atrás do falante (com máscara de pessoa)
- [ ] Interface web para arrastar o vídeo e baixar o resultado
