[email.py](https://github.com/user-attachments/files/28680338/email.py)
from telebot.types import InlineKeyboardButton, InlineKeyboardMarkup
from telebot import types
import requests
import telebot
import sqlite3
import html
import json
import os
import re
import urllib3
from requests.adapters import HTTPAdapter
from urllib3.util.retry import Retry

TOKEN = '8952888704:AAHbLBBqMu_kGiR27VbyA-cpdY5tujTS-S4'
CHANNEL_USERNAME = 'email_kiler'
ADMIN_IDS = [7959368101, 5413202242]
API_URL = "https://zecora0.serv00.net/fake.php"

bot = telebot.TeleBot(TOKEN)

session = requests.Session()
retry = Retry(total=3, backoff_factor=0.5, status_forcelist=[500, 502, 503, 504])
adapter = HTTPAdapter(max_retries=retry, pool_connections=20, pool_maxsize=20)
session.mount('http://', adapter)
session.mount('https://', adapter)

conn = sqlite3.connect('channels.db', check_same_thread=False)
cursor = conn.cursor()
cursor.execute('''CREATE TABLE IF NOT EXISTS channels (id INTEGER PRIMARY KEY, channel_name TEXT, invite_link TEXT)''')

user_tokens = {}
current_messages = {}
current_message_index = {}

if not os.path.exists('data'):
    os.makedirs('data')

if not os.path.exists('data/data.json'):
    with open('data/data.json', 'w') as f:
        json.dump({}, f)

with open('data/data.json', 'r') as f:
    try:
        user_tokens = json.load(f)
    except:
        user_tokens = {}

def call_api(endpoint, params=None, token=None):
    if params is None:
        params = {}
    url = f"{API_URL}?mail={endpoint}"
    if token:
        params['token'] = token
    if params:
        url += '&' + '&'.join([f"{k}={v}" for k, v in params.items()])
    try:
        response = session.get(url, verify=False, timeout=10)
        if response.status_code == 200:
            return response.json()
        else:
            return {'success': False, 'error': f'Error: {response.status_code}'}
    except Exception as e:
        return {'success': False, 'error': f'Connection error: {str(e)}'}

def save_data():
    with open('data/data.json', 'w') as f:
        json.dump(user_tokens, f)

def format_file_size(bytes):
    if bytes == 0:
        return "0 B"
    sizes = ['B', 'KB', 'MB', 'GB']
    i = 0
    while bytes >= 1024 and i < len(sizes) - 1:
        bytes /= 1024.0
        i += 1
    return f"{round(bytes, 2)} {sizes[i]}"

def is_user_member(user_id):
    channels = cursor.execute("SELECT channel_name, invite_link FROM channels").fetchall()
    for ch_name, invite_link in channels:
        try:
            status = bot.get_chat_member(chat_id=ch_name, user_id=user_id).status
            if status not in ["member", "administrator", "creator"]:
                return False, invite_link
        except:
            continue
    return True, None

def send_subscription_request(msg, invite_link):
    name = msg.from_user.first_name
    if invite_link:
        markup = InlineKeyboardMarkup()
        markup.add(InlineKeyboardButton("Join Channel", url=f"{invite_link}"))
        bot.reply_to(msg, f"⚠️ {name}\nPlease join channel first:\n{invite_link}", reply_markup=markup)

def send_subscription_request_callback(call, invite_link):
    name = call.from_user.first_name
    if invite_link:
        markup = InlineKeyboardMarkup()
        markup.add(InlineKeyboardButton("Join Channel", url=f"{invite_link}"))
        bot.edit_message_text(f"⚠️ {name}\nPlease join channel first:\n{invite_link}", call.message.chat.id, call.message.message_id, reply_markup=markup)

@bot.message_handler(commands=['start'])
def start_command(message):
    user_id = message.from_user.id
    is_member, invite_link = is_user_member(user_id)
    if not is_member:
        send_subscription_request(message, invite_link)
        return
    chat_id = message.chat.id
    if str(chat_id) not in user_tokens:
        res = call_api('token')
        if res.get('success'):
            user_tokens[str(chat_id)] = res['token']
            save_data()
    markup = InlineKeyboardMarkup()
    btn_random = InlineKeyboardButton("Random Email", callback_data='rndemail')
    btn_custom = InlineKeyboardButton("Custom Email", callback_data='specifemail')
    btn_list = InlineKeyboardButton("My Emails", callback_data='myemail')
    btn_delete_all = InlineKeyboardButton("Delete All", callback_data='deleteall1')
    markup.add(btn_random, btn_custom)
    markup.add(btn_list)
    markup.add(btn_delete_all)
    bot.reply_to(message, "Welcome to Temp Email Bot!", reply_markup=markup)

@bot.callback_query_handler(func=lambda call: call.data == 'rndemail')
def random_email(call):
    user_id = call.from_user.id
    is_member, invite_link = is_user_member(user_id)
    if not is_member:
        send_subscription_request_callback(call, invite_link)
        return
    chat_id = call.message.chat.id
    token = user_tokens.get(str(chat_id))
    res = call_api('random', {}, token)
    if res.get('success'):
        email = res['email']
        markup = InlineKeyboardMarkup()
        btn_get = InlineKeyboardButton("Get Messages", callback_data=f'getemails:{email}')
        btn_delete = InlineKeyboardButton("Delete Email", callback_data=f'confirm_delete:{email}')
        btn_back = InlineKeyboardButton("Back", callback_data='back_to_start')
        markup.add(btn_get, btn_delete)
        markup.add(btn_back)
        bot.edit_message_text(f"Email created:\n{email}", call.message.chat.id, call.message.message_id, reply_markup=markup)
    else:
        bot.edit_message_text("Error creating email", call.message.chat.id, call.message.message_id)

@bot.callback_query_handler(func=lambda call: call.data == 'specifemail')
def custom_email_domain(call):
    user_id = call.from_user.id
    is_member, invite_link = is_user_member(user_id)
    if not is_member:
        send_subscription_request_callback(call, invite_link)
        return
    chat_id = call.message.chat.id
    token = user_tokens.get(str(chat_id))
    res = call_api('domains', {}, token)
    if res.get('success') and res.get('domains'):
        markup = InlineKeyboardMarkup(row_width=2)
        for domain in res['domains']:
            markup.add(InlineKeyboardButton(domain['name'], callback_data=f'domainis:{domain["name"]}'))
        markup.add(InlineKeyboardButton("Back", callback_data='back_to_start'))
        bot.edit_message_text("Select domain:", call.message.chat.id, call.message.message_id, reply_markup=markup)
    else:
        bot.edit_message_text("Error getting domains", call.message.chat.id, call.message.message_id)

@bot.callback_query_handler(func=lambda call: call.data.startswith('domainis:'))
def get_custom_email(call):
    user_id = call.from_user.id
    is_member, invite_link = is_user_member(user_id)
    if not is_member:
        send_subscription_request_callback(call, invite_link)
        return
    chat_id = call.message.chat.id
    domain = call.data.split(':', 1)[1]
    user_tokens[f'{chat_id}_domain'] = domain
    save_data()
    bot.edit_message_text(f"Domain selected: {domain}\nNow send your email name:", call.message.chat.id, call.message.message_id)

@bot.callback_query_handler(func=lambda call: call.data == 'myemail')
def my_emails(call):
    user_id = call.from_user.id
    is_member, invite_link = is_user_member(user_id)
    if not is_member:
        send_subscription_request_callback(call, invite_link)
        return
    chat_id = call.message.chat.id
    token = user_tokens.get(str(chat_id))
    res = call_api('my-emails', {}, token)
    if res.get('success') and res.get('emails'):
        markup = InlineKeyboardMarkup()
        for email in res['emails']:
            markup.add(InlineKeyboardButton(email, callback_data=f'selectmail:{email}'))
        markup.add(InlineKeyboardButton("Back", callback_data='back_to_start'))
        bot.edit_message_text("Your emails:", call.message.chat.id, call.message.message_id, reply_markup=markup)
    else:
        bot.edit_message_text("No emails found", call.message.chat.id, call.message.message_id)

@bot.callback_query_handler(func=lambda call: call.data.startswith('selectmail:'))
def select_email(call):
    user_id = call.from_user.id
    is_member, invite_link = is_user_member(user_id)
    if not is_member:
        send_subscription_request_callback(call, invite_link)
        return
    email = call.data.split(':', 1)[1]
    markup = InlineKeyboardMarkup()
    btn_get = InlineKeyboardButton("Get Messages", callback_data=f'getemails:{email}')
    btn_delete = InlineKeyboardButton("Delete Email", callback_data=f'confirm_delete:{email}')
    btn_back = InlineKeyboardButton("Back", callback_data='myemail')
    markup.add(btn_get, btn_delete)
    markup.add(btn_back)
    bot.edit_message_text(f"Selected: {email}", call.message.chat.id, call.message.message_id, reply_markup=markup)

@bot.callback_query_handler(func=lambda call: call.data.startswith('getemails:'))
def get_emails(call):
    user_id = call.from_user.id
    is_member, invite_link = is_user_member(user_id)
    if not is_member:
        send_subscription_request_callback(call, invite_link)
        return
    chat_id = call.message.chat.id
    email = call.data.split(':', 1)[1]
    token = user_tokens.get(str(chat_id))
    bot.edit_message_text("Getting messages...", chat_id, call.message.message_id)
    res = call_api('messages', {'email': email}, token)
    if res.get('success') and res.get('messages'):
        total = len(res['messages'])
        current_messages[str(chat_id)] = res['messages']
        current_message_index[str(chat_id)] = 0
        msg = res['messages'][0]
        text = f"Message 1/{total}\nFrom: {msg.get('from', 'Unknown')}\nSubject: {msg.get('subject', 'No subject')}\n\n{msg.get('body_text', 'No content')}"
        markup = InlineKeyboardMarkup()
        if total > 1:
            markup.add(InlineKeyboardButton("Next", callback_data=f'nextmsg:{email}:0'))
        markup.add(InlineKeyboardButton("Refresh", callback_data=f'refresh:{email}'))
        markup.add(InlineKeyboardButton("Back", callback_data='myemail'))
        bot.edit_message_text(text, chat_id, call.message.message_id, reply_markup=markup)
    else:
        markup = InlineKeyboardMarkup()
        markup.add(InlineKeyboardButton("Refresh", callback_data=f'refresh:{email}'))
        markup.add(InlineKeyboardButton("Back", callback_data='myemail'))
        bot.edit_message_text("No messages found", chat_id, call.message.message_id, reply_markup=markup)

@bot.callback_query_handler(func=lambda call: call.data.startswith('nextmsg:'))
def next_message(call):
    chat_id = call.message.chat.id
    data = call.data.split(':')
    email = data[1]
    current_index = int(data[2]) + 1
    messages = current_messages.get(str(chat_id), [])
    if current_index < len(messages):
        current_message_index[str(chat_id)] = current_index
        msg = messages[current_index]
        total = len(messages)
        text = f"Message {current_index+1}/{total}\nFrom: {msg.get('from', 'Unknown')}\nSubject: {msg.get('subject', 'No subject')}\n\n{msg.get('body_text', 'No content')}"
        markup = InlineKeyboardMarkup()
        if current_index + 1 < total:
            markup.add(InlineKeyboardButton("Next", callback_data=f'nextmsg:{email}:{current_index}'))
        if current_index > 0:
            markup.add(InlineKeyboardButton("Previous", callback_data=f'prevmsg:{email}:{current_index}'))
        markup.add(InlineKeyboardButton("Refresh", callback_data=f'refresh:{email}'))
        markup.add(InlineKeyboardButton("Back", callback_data='myemail'))
        bot.edit_message_text(text, chat_id, call.message.message_id, reply_markup=markup)

@bot.callback_query_handler(func=lambda call: call.data.startswith('prevmsg:'))
def prev_message(call):
    chat_id = call.message.chat.id
    data = call.data.split(':')
    email = data[1]
    current_index = int(data[2]) - 1
    if current_index >= 0:
        current_message_index[str(chat_id)] = current_index
        messages = current_messages.get(str(chat_id), [])
        msg = messages[current_index]
        total = len(messages)
        text = f"Message {current_index+1}/{total}\nFrom: {msg.get('from', 'Unknown')}\nSubject: {msg.get('subject', 'No subject')}\n\n{msg.get('body_text', 'No content')}"
        markup = InlineKeyboardMarkup()
        if current_index + 1 < total:
            markup.add(InlineKeyboardButton("Next", callback_data=f'nextmsg:{email}:{current_index}'))
        if current_index > 0:
            markup.add(InlineKeyboardButton("Previous", callback_data=f'prevmsg:{email}:{current_index}'))
        markup.add(InlineKeyboardButton("Refresh", callback_data=f'refresh:{email}'))
        markup.add(InlineKeyboardButton("Back", callback_data='myemail'))
        bot.edit_message_text(text, chat_id, call.message.message_id, reply_markup=markup)

@bot.callback_query_handler(func=lambda call: call.data.startswith('refresh:'))
def refresh_emails(call):
    user_id = call.from_user.id
    is_member, invite_link = is_user_member(user_id)
    if not is_member:
        send_subscription_request_callback(call, invite_link)
        return
    chat_id = call.message.chat.id
    email = call.data.split(':', 1)[1]
    token = user_tokens.get(str(chat_id))
    res = call_api('messages', {'email': email}, token)
    if res.get('success') and res.get('messages'):
        total = len(res['messages'])
        current_messages[str(chat_id)] = res['messages']
        current_message_index[str(chat_id)] = 0
        msg = res['messages'][0]
        text = f"Message 1/{total}\nFrom: {msg.get('from', 'Unknown')}\nSubject: {msg.get('subject', 'No subject')}\n\n{msg.get('body_text', 'No content')}"
        markup = InlineKeyboardMarkup()
        if total > 1:
            markup.add(InlineKeyboardButton("Next", callback_data=f'nextmsg:{email}:0'))
        markup.add(InlineKeyboardButton("Refresh", callback_data=f'refresh:{email}'))
        markup.add(InlineKeyboardButton("Back", callback_data='myemail'))
        bot.edit_message_text(text, chat_id, call.message.message_id, reply_markup=markup)
    else:
        bot.edit_message_text("No messages found", chat_id, call.message.message_id)

@bot.callback_query_handler(func=lambda call: call.data.startswith('confirm_delete:'))
def confirm_delete_email(call):
    user_id = call.from_user.id
    is_member, invite_link = is_user_member(user_id)
    if not is_member:
        send_subscription_request_callback(call, invite_link)
        return
    email = call.data.split(':', 1)[1]
    markup = InlineKeyboardMarkup()
    btn_confirm = InlineKeyboardButton("Yes, Delete", callback_data=f'delete:{email}')
    btn_cancel = InlineKeyboardButton("Cancel", callback_data='back_to_start')
    markup.add(btn_confirm, btn_cancel)
    bot.edit_message_text(f"Delete {email}?", call.message.chat.id, call.message.message_id, reply_markup=markup)

@bot.callback_query_handler(func=lambda call: call.data.startswith('delete:'))
def delete_email(call):
    user_id = call.from_user.id
    is_member, invite_link = is_user_member(user_id)
    if not is_member:
        send_subscription_request_callback(call, invite_link)
        return
    chat_id = call.message.chat.id
    email = call.data.split(':', 1)[1]
    token = user_tokens.get(str(chat_id))
    res = call_api('delete-email', {'email': email}, token)
    if res.get('success'):
        bot.edit_message_text("Email deleted", chat_id, call.message.message_id)
    else:
        bot.edit_message_text("Error deleting email", chat_id, call.message.message_id)

@bot.callback_query_handler(func=lambda call: call.data == 'deleteall1')
def confirm_delete_all(call):
    user_id = call.from_user.id
    is_member, invite_link = is_user_member(user_id)
    if not is_member:
        send_subscription_request_callback(call, invite_link)
        return
    markup = InlineKeyboardMarkup()
    btn_confirm = InlineKeyboardButton("Yes, Delete All", callback_data="deleteall2")
    btn_cancel = InlineKeyboardButton("Cancel", callback_data="back_to_start")
    markup.add(btn_confirm, btn_cancel)
    bot.edit_message_text("Delete ALL emails?", call.message.chat.id, call.message.message_id, reply_markup=markup)

@bot.callback_query_handler(func=lambda call: call.data == 'deleteall2')
def delete_all_emails(call):
    user_id = call.from_user.id
    is_member, invite_link = is_user_member(user_id)
    if not is_member:
        send_subscription_request_callback(call, invite_link)
        return
    chat_id = call.message.chat.id
    token = user_tokens.get(str(chat_id))
    res = call_api('delete-all', {}, token)
    if res.get('success'):
        bot.edit_message_text("All emails deleted", chat_id, call.message.message_id)
    else:
        bot.edit_message_text("Error deleting emails", chat_id, call.message.message_id)

@bot.callback_query_handler(func=lambda call: call.data == 'back_to_start')
def back_to_main(call):
    start_command(call.message)

@bot.message_handler(func=lambda message: True)
def handle_custom_email_name(message):
    chat_id = message.chat.id
    if f'{chat_id}_domain' in user_tokens:
        domain = user_tokens[f'{chat_id}_domain']
        email_name = message.text.strip()
        if re.search("[\u0600-\u06FF]", email_name):
            bot.send_message(chat_id, "Use only English letters and numbers")
            return
        token = user_tokens.get(str(chat_id))
        res = call_api('custom', {'name': email_name, 'domain': domain}, token)
        del user_tokens[f'{chat_id}_domain']
        save_data()
        if res.get('success'):
            email = res['email']
            markup = InlineKeyboardMarkup()
            btn_get = InlineKeyboardButton("Get Messages", callback_data=f'getemails:{email}')
            btn_delete = InlineKeyboardButton("Delete Email", callback_data=f'confirm_delete:{email}')
            btn_back = InlineKeyboardButton("Back", callback_data='back_to_start')
            markup.add(btn_get, btn_delete)
            markup.add(btn_back)
            bot.send_message(chat_id, f"Email created:\n{email}", reply_markup=markup)
        else:
            bot.send_message(chat_id, "Error creating email")

urllib3.disable_warnings(urllib3.exceptions.InsecureRequestWarning)
print("Bot started!")
bot.remove_webhook()
bot.infinity_polling()
