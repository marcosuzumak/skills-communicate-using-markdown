# 📚 Daily Learning Log - [Inserir Data]

> *"A consistência é a chave para o domínio."* 🚀

---

## 🌅 Morning Planning

<img alt="Cloudy morning" src="https://octodex.github.com/images/cloud.jpg" width="120" align="right" />

**🎯 Foco do Dia:** Estruturar o blog no GitHub Pages e estudar processamento de mídia.

### 📝 Tarefas
- [x] Check out the [GitHub Blog](https://github.blog/) for topic ideas.
- [ ] Learn about [GitHub Pages](https://skills.github.com/#first-day-on-github).
- [ ] Convert my first blog post into an actual webpage.

---

## 🔄 Review & Snippets

### 🎬 Converter Vídeo (Dark Mode ➡️ Light Mode)
Hoje aprendi a usar o [FFmpeg](https://www.ffmpeg.org) para inverter as cores de um vídeo, mantendo o aspecto natural da imagem sem distorcer as cores principais.

**Comando:**
```bash
ffmpeg -i input.mp4 -vf "negate,hue=h=180,eq=contrast=1.2:saturation=1.1" output.mp4
