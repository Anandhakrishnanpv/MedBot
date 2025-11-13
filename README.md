# MedBot
This whole code creates a smart medical chatbot that combines a retrieval system and a medical language model to give accurate answers. It uses MedAlpaca-7B (4-bit) as the main medical reasoning model, and it also uses SentenceTransformer (all-MiniLM-L6-v2) to convert text into embeddings. A FAISS index is used to search similar medical questions and answers. When the user asks something, the system first tries to find relevant medical information using FAISS, then passes that information to MedAlpaca so it can generate a correct and clear answer. The chatbot uses different rules for factual questions (symptoms, causes, definitions) and complex questions (explanations, comparisons). Finally, it adds a safety disclaimer and displays the answer through a simple chat interface. Overall, it combines retrieval + generation to give more accurate medical responses while keeping everything lightweight using 4-bit quantization.

📌 Tools & Models Used (Point-wise)

MedAlpaca-7B (4-bit quantized using BitsAndBytes) → main medical text-generation model

BitsAndBytes (bnB) → used to load model in 4-bit to save GPU memory

HuggingFace Transformers → loads model, tokenizer, and text-generation pipeline

SentenceTransformer (all-MiniLM-L6-v2) → converts questions into embeddings

FAISS (Facebook AI Similarity Search) → retrieves most similar medical questions/answers

PyTorch → backend for running the model

Google Drive → stores FAISS index in a pickle file

Python REPL chat loop → interactive chatbot interface
