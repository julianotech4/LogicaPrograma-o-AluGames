🎲 AluGames - Sistema de Aluguel de Board Games
🚀 Visão Geral do Projeto
Aplicação web dinâmica para gerenciamento de aluguel de board games, demonstrando lógica de programação sólida e habilidades de manipulação do DOM através de uma interface intuitiva.

💻 Implementação Técnica
Lógica Principal e Conceitos de Programação
javascript
function alterarStatus(id) {
    const gameClicado = document.getElementById(`game-${id}`);
    const imagem = gameClicado.querySelector('.dashboard__item__img');
    const botao = gameClicado.querySelector('.dashboard__item__button');
    
    // Lógica de Gerenciamento de Estado
    if (imagem.classList.contains('dashboard__item__img--rented')) {
        // Lógica de Devolução do Jogo
        imagem.classList.remove('dashboard__item__img--rented');
        botao.classList.remove('dashboard__item__button--return');
        botao.textContent = 'Alugar';
    } else {
        // Lógica de Aluguel do Jogo
        imagem.classList.add('dashboard__item__img--rented');
        botao.classList.add('dashboard__item__button--return');
        botao.textContent = 'Devolver';
    }
}
🛠️ Conceitos de Programação Demonstrados
1. Design de Funções e Parâmetros
Arquitetura de Funções Limpas: Princípio de responsabilidade única

Lógica Parametrizada: Função reutilizável manipulando múltiplas instâncias

Gerenciamento de Escopo: Declaração e escopagem adequada de variáveis

2. Manipulação do DOM e Seleção de Elementos
javascript
// Targeting eficiente de elementos usando template literals
const gameClicado = document.getElementById(`game-${id}`);

// Query de elementos com escopo dentro do contexto pai
const imagem = gameClicado.querySelector('.dashboard__item__img');
Seleção Precisa de Elementos: Uso de getElementById e querySelector

Template Strings: Concatenação dinâmica de IDs

Otimização de Performance: Busca escopada dentro de elementos pai

3. Controle de Fluxo e Lógica Condicional
javascript
// Estrutura condicional clara para gerenciamento de estados
if (imagem.classList.contains('dashboard__item__img--rented')) {
    // Estado: Devolução
} else {
    // Estado: Aluguel
}
Tomada de Decisão Estruturada: If/else para alternância de estados

Verificação de Estado: Uso de classList.contains para verificação

Lógica Binária: Gerenciamento de dois estados distintos

4. Manipulação de Estados e Interface
javascript
// Alteração dinâmica de classes CSS
imagem.classList.add('dashboard__item__img--rented');
botao.classList.remove('dashboard__item__button--return');

// Atualização de conteúdo textual
botao.textContent = 'Devolver';
Gerenciamento de Classes CSS: Adição/remoção dinâmica

Atualização de Interface: Sincronização entre estado e UI

Feedback Visual: Alterações visuais baseadas no estado

🎯 Habilidades Técnicas Demonstradas
Lógica de Programação
✅ Estruturas de controle (if/else)

✅ Funções e parâmetros

✅ Manipulação de estados

✅ Controle de fluxo de execução

Manipulação do DOM
✅ Seleção precisa de elementos

✅ Modificação dinâmica de conteúdo

✅ Gerenciamento de classes CSS

✅ Atualização de interface em tempo real

JavaScript ES6+
✅ Template literals

✅ Const declarations

✅ Arrow functions (se aplicável)

✅ Modern DOM APIs

📈 Competências do Desenvolvedor
Pensamento Lógico: Resolução de problemas através de estruturas condicionais

Clean Code: Funções bem estruturadas e código legível

UX/UI Integration: Sincronização perfeita entre lógica e interface

Performance Awareness: Seleção eficiente de elementos DOM

State Management: Controle consistente de estados da aplicação

