# Rule-Based-AI-Chatbot-
a simple rule-based chatbot that responds to predefined user inputs. Key Requirements:  • Handle greetings and exit  commands  • Use if-else logic for  responses  • Run in a continuous loop  Key Skills:  Control flow, decision- making logic, basic AI  concepts
print("🤖 Welcome to SimpleBot! Type 'bye' to exit.\n")

while True:
    user_input = input("You: ").strip().lower()
    
    if user_input in ["hi", "hello", "hey"]:
        print("Bot: Hello! Nice to meet you 😊")
    elif "how are you" in user_input:
        print("Bot: I'm doing great, thank you!")
    elif user_input in ["bye", "goodbye", "exit", "quit"]:
        print("Bot: Goodbye! Have a great day! 👋")
        break
    else:
        print("Bot: Sorry, I didn't understand that.")
    
    print() 
