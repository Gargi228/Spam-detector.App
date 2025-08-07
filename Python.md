# Spam-detector.App
An app made by Gargi and Rakvinder to check if the message received by you is a spam message or not. This app is a spam classifier.
pip.streamlit
import streamlit as st

s=("win","free","prize","money","lottery","click","buy now","urgent","cash","offer")
print("Welcome to spam message classifier !")
print("Type your message below to check if it's spam or not")
def spam(message):
    message=message.lower()
    for word in s:
        if word in message:
            return True
    return False
while True:
    value=input("Enter your message (or type 'exit' to quit)")
    if value.lower()=="exit":
        print("Exiting the spam classifier ! Goodbye ! Have a nice day !")
        break
    if spam(value):
         print("This message is likely to be **SPAM** !! ")
    else:
         print("The message seems to be **NOT SPAM**")
python-dotenv
