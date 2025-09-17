# 🎯 Fokus  

Fokus é uma aplicação de **Técnica Pomodoro**, desenvolvida em **HTML, CSS e JavaScript**, para ajudar você a gerenciar melhor seu tempo.  
A cada sessão, você pode alternar entre períodos de **foco**, **descanso curto** e **descanso longo**, enquanto ouve uma música relaxante.  


## 🚀 Funcionalidades  

✅ **Timer Pomodoro** com 3 modos:  
- ⏳ **Foco** - 25 minutos para concentração máxima.  
- ☕ **Descanso Curto** - 5 minutos para uma pausa rápida.  
- 🛋️ **Descanso Longo** - 15 minutos para recarregar as energias.  

✅ **Feedback sonoro e visual**:  
- Música ambiente que pode ser ativada ou desativada.  
- Sons de **play**, **pause** e **alerta** ao final do ciclo.  
- Alteração do **plano de fundo** e do **texto da tela** conforme o modo escolhido.  

✅ **Botão de iniciar/pausar** o cronômetro, com mudança de ícone em tempo real.  

✅ **Interface responsiva** e fácil de usar.  


## 🖼️ Demonstração  

<p align="center">
  <img src="imagens/Foco.gif" alt="Demonstração da aplicação Fokus" width="600"/>
</p>  

## 🌐 Acesse o Projeto

🔗 **[Clique aqui para ver no GitHub Pages](https://yasmim123456.github.io/pomodoro-fokus/)**

## 🛠️ Tecnologias Utilizadas  

- **HTML5** – Estrutura do projeto  
- **CSS3** – Estilização responsiva e troca de temas  
- **JavaScript (ES6+)** –  
  - Controle do cronômetro com `setInterval`  
  - Manipulação do DOM (`querySelector`, `innerHTML`)  
  - Alteração dinâmica de imagem e texto  
  - Reprodução de áudios usando `Audio()`  


## 🧩 Detalhes Técnicos  

O código utiliza:  
- Uma variável `tempoDecorridoEmSegundos` para armazenar os segundos restantes.  
- A função `contagemRegressiva()` para diminuir o tempo a cada segundo.  
- A função `alterarContexto()` para trocar o tema e resetar o timer.  
- O `setInterval` é armazenado em `intervaloId` para que possa ser pausado ou zerado.  
- O tempo é exibido no formato `mm:ss` usando `toLocaleString('pt-BR')`.  
 
