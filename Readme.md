# 📊 Sistema de Expansão TICNES

## 🌟 Visão Geral
Sistema de Suporte à Decisão para análise estratégica da expansão de Centros de Formação Profissional da TICNES. O sistema utiliza algoritmos inteligentes para identificar onde a procura é maior e se a abertura de novas unidades é financeiramente sustentável.

## 🎯 Objetivos
- Identificar localidades com alta procura não atendida
- Evitar saturação de mercado
- Otimizar investimentos em nova infraestrutura
- Fornecer dados concretos para tomada de decisão

## 🚀 Funcionalidades Principais

### 🔧 Módulo de Configuração
- **Massa Crítica Mínima**: Define número mínimo de alunos para justificar novo centro
- **Distância Máxima Atendida**: Configura raio de alcance dos centros existentes
- **Gestão de Centros Existentes**: Lista de localidades com infraestrutura atual

### 👥 Módulo de Alunos
- **Registo Completo**: Nome, localidade, curso e distância até centro atual
- **Normalização Automática**: Tratamento inteligente de dados de entrada
- **Persistência Local**: Dados salvos automaticamente no navegador

### 📈 Módulo de Análise
- **Agrupamento por Localidade**: Análise de densidade demográfica
- **Filtro de Procura Não Atendida**: Considera apenas alunos fora do raio de alcance
- **Prevenção de Saturação**: Verifica se localidade já tem centro
- **Sistema de Prioridade**: Ranking baseado em massa crítica e distância média

### 📊 Módulo de Relatórios
- **Tabela de Resultados**: Análise detalhada por localidade
- **Indicadores KPIs**: Métricas-chave para tomada de decisão
- **Recomendações Personalizadas**: Sugestões baseadas em dados concretos

## 🛠️ Tecnologias Utilizadas

### Frontend
- **HTML5**: Estrutura semântica moderna
- **CSS3**: Estilização com Tailwind CSS
- **JavaScript ES6+**: Lógica de negócio e algoritmos

### Armazenamento
- **localStorage**: Persistência de dados no navegador
- **JSON**: Formato padrão para serialização

### Design
- **Dashboard Moderno**: Interface profissional e intuitiva
- **Responsivo**: Funciona em desktop e dispositivos móveis
- **UX/UI Otimizado**: Experiência de usuário fluida

## 📋 Requisitos do Sistema

### Técnicos
- Navegador moderno (Chrome 90+, Firefox 88+, Safari 14+)
- JavaScript habilitado
- Conexão à internet (apenas para CDN do Tailwind)

### Funcionais
- Sistema operacional: Windows, macOS, Linux ou Android
- Resolução mínima: 1024×768 pixels
- Memória: 512MB RAM mínimo

## 🏗️ Arquitetura do Sistema

### Componentes Principais
1. **Interface do Usuário**: Dashboard interativo
2. **Motor de Análise**: Algoritmos de processamento
3. **Camada de Dados**: Persistência no localStorage
4. **Gerador de Relatórios**: Visualização de resultados

### Fluxo de Dados