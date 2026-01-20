# Keras Functional API Examples

This repository contains practical examples of using **Keras Functional API** for building deep learning models with single inputs, multiple inputs, and multiple outputs. The Functional API provides flexibility for designing complex models beyond the limitations of the Sequential API.

---

## Table of Contents

- [Files](#files)
- [Overview](#overview)
- [Examples](#examples)
  - [Single Input Model](#single-input-model)
  - [Multiple Input Model](#multiple-input-model)
  - [Multiple Output Model (Age & Gender)](#multiple-output-model-age--gender)
- [Resources](#resources)

---

## Files

| File Name | Description |
|-----------|-------------|
| `functional_api_single_input.ipynb` | Demonstrates building a simple model with a single input using Keras Functional API |
| `functional_api_single_input.PNG` | Screenshot of the model architecture for the single input example |
| `functional_api_multiple_input.ipynb` | Example of a model that accepts multiple inputs |
| `functional_api_multiple_input.PNG` | Screenshot of the model architecture for the multiple input example |
| `functional_model_multiple_output_ageANDgender.ipynb` | Example showing a model with multiple outputs (predicting age and gender) |

---

## Overview

The **Keras Functional API** allows you to:

- Define complex models with multiple inputs and outputs.
- Share layers across different parts of a model.
- Create models with non-linear topology (e.g., multi-branch models).

Unlike the Sequential API, Functional API gives more flexibility for advanced model architectures.

---

## Examples

### Single Input Model

- Input: One feature vector
- Architecture: Input → Dense Layers → Output
- File: `functional_api_single_input.ipynb`
- Screenshot: `functional_api_single_input.PNG`

### Multiple Input Model

- Inputs: Multiple feature vectors or modalities
- Architecture: Each input processed separately → Concatenation → Dense Layers → Output
- File: `functional_api_multiple_input.ipynb`
- Screenshot: `functional_api_multiple_input.PNG`

### Multiple Output Model (Age & Gender)

- Input: Single or multiple features
- Outputs: 
  - Age prediction (regression)
  - Gender prediction (classification)
- Architecture: Shared layers → Separate output layers for each target
- File: `functional_model_multiple_output_ageANDgender.ipynb`

---

## Resources

- [Keras Functional API Guide - Machine Learning Mastery](https://machinelearningmastery.com/keras-functional-api-deep-learning/)
- [YouTube Tutorial by [Link]](https://www.youtube.com/watch?v=OvQQP1QVru8&list=PLKnIA16_RmvYuZauWaPlRTC54KxSNLtNn&index=54)

---

## How to Run

1. Run in Colab
