Source: https://youtu.be/zjkBMFhNj_g?si=fsy-9bIn-boHT96R

# LLM
What is LLM in simple words?

## llama-2-70B

<img width="815" height="449" alt="image" src="https://github.com/user-attachments/assets/12e80bcb-2238-4643-8ab3-7e90bd657098" />

And this setup can be dowloaded and run in local and this is known as model inference.

Model inference is the process of using a trained machine learning model to make predictions or generate outputs from new, unseen input data.

Modal Training : this is important thing which led to those say 70B parameters

## How training is being done?
<img width="573" height="321" alt="image" src="https://github.com/user-attachments/assets/a5392fb8-e116-4579-b175-ee1067e9c587" />

1. Chunk of the internet ~10TB of text by crawling the internet
2. 6000 GPUs for 12 days ~2$M => compressing the text in zip form (lets say) => parameters.zip (~140GB)
   compression ratio=> 100
   this can be considered as lossy compression

## Neural Network

<img width="573" height="321" alt="image" src="https://github.com/user-attachments/assets/72f34247-ce11-43dd-b747-d3586baf72eb" />

1. Predicts the next word in the sequence
2. Next word prediction forces the neural network to learn a lot about the world.
3. The network "dreams" internet documents
   ```
   The network learns patterns from internet documents during training by adjusting its internal parameters (weights). 
   It doesn't store or remember every document; 
   it learns a compressed representation of patterns, facts, and relationships.
   ```


## How does it work? Transformer Neural Network [PRE-TRAIING]

<img width="436" height="346" alt="image" src="https://github.com/user-attachments/assets/e9c4bb54-4e51-4e9e-81a4-5dc0f9406248" />

1. Billions of parameters are dispersed through the network
2. We know how to iteratively adjust them to make it better at prediction
3. We can measure that this works, but we don't really know how the billion pf parameters collabotate to do it
4. We can think of LLMs as mostly inscrutable artifacts,  develop correspondingly sophisticated evaluations

We don't currently understand how the LLM work fully.
We can only measure the behaviour of output of LLMs and these models.


## Training the Assistant - Assistant Model [FINE TUNING]

Fine Tuning

We will swap the training data with new data.
Company hire the persons they ask question and LLM answer it and then people will give ideal response
and in this way LLM get trained on personalised data.

Its about chaning the formatting from internet to Q&A way.

## Summary
<img width="756" height="424" alt="image" src="https://github.com/user-attachments/assets/0d53e2d9-6366-4dea-aff8-ec8a51c8f9f4" />

## Extra Mile

Reinforcement Learning from Human Feedback (RLHF)
  Humans help the model learn which answers are more helpful, accurate, and appropriate by comparing answers of two or more assistant model.

<img width="752" height="399" alt="image" src="https://github.com/user-attachments/assets/24acc11c-f902-4f11-a0ac-b95d2e3645c5" />

## Labelling
 ### Increasingly, labeling is human-machine collaboration





   


