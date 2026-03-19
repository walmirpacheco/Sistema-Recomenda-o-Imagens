# 🖼️ Sistema de Recomendação por Imagens

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/seu-usuario/seu-repositorio/blob/main/recomendacao_imagens.ipynb)

## 📋 Sobre o Projeto

Este projeto implementa um sistema de recomendação baseado em similaridade de imagens usando Deep Learning. O sistema é capaz de:

- 🎯 **Treinar com 4 imagens de referência** fornecidas pelo usuário
- 🔍 **Extrair características visuais** usando ResNet18 pré-treinado
- 🤝 **Encontrar imagens similares** através de similaridade de cosseno
- 📊 **Visualizar recomendações** com scores de similaridade

## 🚀 Funcionalidades

- ✅ Upload de até 4 imagens para treinamento
- ✅ Extração automática de features usando CNN
- ✅ Busca eficiente com FAISS (Facebook AI Similarity Search)
- ✅ Interface visual interativa
- ✅ Testes com novas imagens
- ✅ Métricas de similaridade em tempo real

## 📦 Dependências

```python
# Instalação automática no Colab
!pip install numpy pillow torch torchvision matplotlib faiss-cpu
