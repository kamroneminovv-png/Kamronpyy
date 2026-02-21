print("Eminov Kamron | @Mr_Eminovv")
# -*- coding: utf-8 -*- import pyfiglet import asyncio import os import uuid import hashlib import platform import requests import sys import random from colorama import init, Fore, Back, Style from telethon import TelegramClient from telethon.tl.functions.channels import ( CreateChannelRequest, InviteToChannelRequest, JoinChannelRequest, LeaveChannelRequest, TogglePreHistoryHiddenRequest, ) from telethon.tl.functions.messages import SendReactionRequest from telethon.tl.functions.account import GetPasswordRequest from telethon.tl.types import ReactionEmoji from telethon.errors import ( SessionPasswordNeededError, UserAlreadyParticipantError, ChatNotModifiedError, ) from telethon import functions # Sozlamalar API_ID = 20849280 API_HASH = '4e2b1813e7b59dfb984d99e0e8c51b04' BOT_USERNAME = "tinglabot" SESSIONS_DIR = "sessions" API_KEY = "ishlakod" SECRET_TOKEN = "kodishla" if not os.path.exists(SESSIONS_DIR): os.makedirs(SESSIONS_DIR) # Yordamchi funksiyalar def clear_screen(): os.system('cls' if os.name == 'nt' else 'clear') def get_sessions(): return [f.split('.')[0] for f in os.listdir(SESSIONS_DIR) if f.endswith('.session')] ID_FILE = "device_id.txt" # Hozir ishlayotgan fayl nomi (self-delete uchun) SELF_FILE = os.path.abspath(file) # Qurilmaga unikal ID yozib qo’yamiz if not os.path.exists(ID_FILE): device_id = str(uuid.uuid4()) with open(ID_FILE, "w") as f: f.write(device_id) else: with open(ID_FILE, "r") as f: device_id = f.read().strip() # Signature yaratamiz signature = hashlib.sha256((device_id + SECRET_TOKEN).encode()).hexdigest() # Serverga yuboramiz url = "https://68f77a7f47cf9.myxvest1.ru/Termuxguruxkolar/Akamga/secure_api.php" params = { "api": API_KEY, "id": device_id, "signature": signature } response = requests.get(url, params=params) server_msg = response.text.strip() print("Server javobi:", server_msg) # Agar server OK demasa o‘zini va ID faylni o‘chiradi if server_msg != "OK": print("\n Ruxsat yo‘q! Kod va fayl o‘chirildi. @termux_os") # ID faylni o'chiramiz try: if os.path.exists(ID_FILE): os.remove(ID_FILE) except: pass # PY faylning o‘zini o‘chiradi try: os.remove(SELF_FILE) except: pass sys.exit() # Hammasi OK print("\n Ruxsat berildi! Kod ishlashda davom etmoqda...\n") def list_accounts(): clear_screen() sessions = get_sessions() print("=== FAOL AKKAUNTLAR ===") if not sessions: print("Hech qanday faol akkaunt yo'q!") else: for i, s in enumerate(sessions, 1): print(f"{i}. {s}") input("\nEnter bosing...") # Hisob qo'shish async def add_account(): clear_screen() session_name = input("Yangi session nomi (masalan: user1): ").strip() if not session_name: print("Noto'g'ri nom!") input("\nEnter bosing...") return session_path = os.path.join(SESSIONS_DIR, session_name) client = TelegramClient(session_path, API_ID, API_HASH) try: await client.start() me = await client.get_me() print(f"\nMuvaffaqiyatli ulandi: {me.first_name} ({me.phone})") except Exception as e: print(f"Ulanishda xato: {e}") finally: await client.disconnect() input("\nEnter bosing...") # Hisobni o'chirish def delete_account(): clear_screen() sessions = get_sessions() if not sessions: print("Hech qanday akkaunt mavjud emas!") input("\nEnter bosing...") return print("=== HISOBNI O'CHIRISH ===") for i, s in enumerate(sessions, 1): print(f"{i}. {s}") choice = input("\nO'chirmoqchi bo'lgan akkauntni tanlang (raqam): ").strip() try: idx = int(choice) - 1 if 0 <= idx < len(sessions): session_file = os.path.join(SESSIONS_DIR, sessions[idx] + ".session") os.remove(session_file) print(f"{sessions[idx]} muvaffaqiyatli o'chirildi!") else: print("Noto'g'ri raqam!") except Exception as e: print(f"Xatolik: {e}") input("\nEnter bosing...") # Guruh yaratish async def create_single_group(client: TelegramClient, group_number: int): try: print(f" Guruh {group_number} yaratilmoqda...") result = await client(CreateChannelRequest( title=f'Avto Guruh {group_number}', about='@tinglabot qoshildi.

# -*- coding: utf-8 -*-

import pyfiglet
import asyncio
import os
import platform
import random
from colorama import init, Fore, Back, Style
from telethon import TelegramClient
from telethon.tl.functions.channels import (
    CreateChannelRequest,
    InviteToChannelRequest,
    JoinChannelRequest,
    LeaveChannelRequest,
    TogglePreHistoryHiddenRequest,
)
from telethon.tl.functions.messages import SendReactionRequest
from telethon.tl.functions.account import GetPasswordRequest
from telethon.tl.types import ReactionEmoji
from telethon.errors import (
    SessionPasswordNeededError,
    UserAlreadyParticipantError,
    ChatNotModifiedError,
)
from telethon import functions

# ================== SOZLAMALAR ==================

API_ID = 22210367
API_HASH = '29a1097b9da5f9a6e8bafaaee6dc6ae4'
BOT_USERNAME = "tinglabot"
SESSIONS_DIR = "sessions"

if not os.path.exists(SESSIONS_DIR):
    os.makedirs(SESSIONS_DIR)

# ================== YORDAMCHI ==================

def clear_screen():
    os.system('cls' if os.name == 'nt' else 'clear')

def get_sessions():
    return [f.split('.')[0] for f in os.listdir(SESSIONS_DIR) if f.endswith('.session')]

# ================== AKKAUNTLAR ==================

def list_accounts():
    clear_screen()
    sessions = get_sessions()
    print("=== FAOL AKKAUNTLAR ===")
    if not sessions:
        print("Hech qanday faol akkaunt yo'q!")
    else:
        for i, s in enumerate(sessions, 1):
            print(f"{i}. {s}")
    input("\nEnter bosing...")

async def add_account():
    clear_screen()
    session_name = input("Yangi session nomi (masalan: user1): ").strip()
    if not session_name:
        print("Noto'g'ri nom!")
        input("\nEnter bosing...")
        return

    session_path = os.path.join(SESSIONS_DIR, session_name)
    client = TelegramClient(session_path, API_ID, API_HASH)

    try:
        await client.start()
        me = await client.get_me()
        print(f"\nMuvaffaqiyatli ulandi: {me.first_name} ({me.phone})")
    except Exception as e:
        print(f"Ulanishda xato: {e}")
    finally:
        await client.disconnect()

    input("\nEnter bosing...")

def delete_account():
    clear_screen()
    sessions = get_sessions()
    if not sessions:
        print("Hech qanday akkaunt mavjud emas!")
        input("\nEnter bosing...")
        return

    print("=== HISOBNI O'CHIRISH ===")
    for i, s in enumerate(sessions, 1):
        print(f"{i}. {s}")

    choice = input("\nO'chirmoqchi bo'lgan akkauntni tanlang (raqam): ").strip()
    try:
        idx = int(choice) - 1
        if 0 <= idx < len(sessions):
            session_file = os.path.join(SESSIONS_DIR, sessions[idx] + ".session")
            os.remove(session_file)
            print(f"{sessions[idx]} muvaffaqiyatli o'chirildi!")
        else:
            print("Noto'g'ri raqam!")
    except Exception as e:
        print(f"Xatolik: {e}")

    input("\nEnter bosing...")

# ================== GURUH YARATISH ==================

async def create_single_group(client: TelegramClient, group_number: int):
    try:
        print(f" Guruh {group_number} yaratilmoqda...")

        result = await client(CreateChannelRequest(
            title=f'Avto Guruh {group_number}',
            about='@tinglabot qo‘shildi.',
            megagroup=True
        ))

        channel = result.chats[0]

        try:
            await client(InviteToChannelRequest(
                channel=channel,
                users=[BOT_USERNAME]
            ))
        except UserAlreadyParticipantError:
            pass

        print(f" Guruh {group_number} tayyor!")

    except Exception as e:
        print(f"Xato: {e}")

# ================== ASOSIY MENYU ==================

async def main():
    while True:
        clear_screen()
        print("""
1️⃣  Akkauntlarni ko‘rish
2️⃣  Akkaunt qo‘shish
3️⃣  Akkaunt o‘chirish
4️⃣  Guruh yaratish
0️⃣  Chiqish
""")

        choice = input("Tanlang: ").strip()from colorama import init, Fore, Back, Style
from telethon import TelegramClient
from telethon.tl.functions.channels import (
    CreateChannelRequest,
    InviteToChannelRequest,
    JoinChannelRequest,
    LeaveChannelRequest,
    TogglePreHistoryHiddenRequest,
)
from telethon.tl.functions.messages import SendReactionRequest
from telethon.tl.functions.account import GetPasswordRequest
from telethon.tl.types import ReactionEmoji
from telethon.errors import (
    SessionPasswordNeededError,
    UserAlreadyParticipantError,
    ChatNotModifiedError,
)
from telethon import functions

# ================== SOZLAMALAR ==================

API_ID = 22210367
API_HASH = '29a1097b9da5f9a6e8bafaaee6dc6ae4'
BOT_USERNAME = "tinglabot"
SESSIONS_DIR = "sessions"

if not os.path.exists(SESSIONS_DIR):
    os.makedirs(SESSIONS_DIR)

# ================== YORDAMCHI ==================

def clear_screen():
    os.system('cls' if os.name == 'nt' else 'clear')

def get_sessions():
    return [f.split('.')[0] for f in os.listdir(SESSIONS_DIR) if f.endswith('.session')]

# ================== AKKAUNTLAR ==================

def list_accounts():
    clear_screen()
    sessions = get_sessions()
    print("=== FAOL AKKAUNTLAR ===")
    if not sessions:
        print("Hech qanday faol akkaunt yo'q!")
    else:
        for i, s in enumerate(sessions, 1):
            print(f"{i}. {s}")
    input("\nEnter bosing...")

async def add_account():
    clear_screen()
    session_name = input("Yangi session nomi (masalan: user1): ").strip()
    if not session_name:
        print("Noto'g'ri nom!")
        input("\nEnter bosing...")
        return

    session_path = os.path.join(SESSIONS_DIR, session_name)
    client = TelegramClient(session_path, API_ID, API_HASH)

    try:
        await client.start()
        me = await client.get_me()
        print(f"\nMuvaffaqiyatli ulandi: {me.first_name} ({me.phone})")
    except Exception as e:
        print(f"Ulanishda xato: {e}")
    finally:
        await client.disconnect()

    input("\nEnter bosing...")

def delete_account():
    clear_screen()
    sessions = get_sessions()
    if not sessions:
        print("Hech qanday akkaunt mavjud emas!")
        input("\nEnter bosing...")
        return

    print("=== HISOBNI O'CHIRISH ===")
    for i, s in enumerate(sessions, 1):
        print(f"{i}. {s}")

    choice = input("\nO'chirmoqchi bo'lgan akkauntni tanlang (raqam): ").strip()
    try:
        idx = int(choice) - 1
        if 0 <= idx < len(sessions):
            session_file = os.path.join(SESSIONS_DIR, sessions[idx] + ".session")
            os.remove(session_file)
            print(f"{sessions[idx]} muvaffaqiyatli o'chirildi!")
        else:
            print("Noto'g'ri raqam!")
    except Exception as e:
        print(f"Xatolik: {e}")

    input("\nEnter bosing...")

# ================== GURUH YARATISH ==================

async def create_single_group(client: TelegramClient, group_number: int):
    try:
        print(f" Guruh {group_number} yaratilmoqda...")

        result = await client(CreateChannelRequest(
            title=f'Avto Guruh {group_number}',
            about='@tinglabot qo‘shildi.',
            megagroup=True
        ))

        channel = result.chats[0]

        try:
            await client(InviteToChannelRequest(
                channel=channel,
                users=[BOT_USERNAME]
            ))
        except UserAlreadyParticipantError:
            pass

        print(f" Guruh {group_number} tayyor!")

    except Exception as e:
        print(f"Xato: {e}")

# ================== ASOSIY MENYU ==================

async def main():
    while True:
        clear_screen()
        print("""
1️⃣  Akkauntlarni ko‘rish
2️⃣  Akkaunt qo‘shish
3️⃣  Akkaunt o‘chirish
4️⃣  Guruh yaratish
0️⃣  Chiqish
""")

        choice = input("Tanlang: ").strip()if choice == "1":
            list_accounts()
        elif choice == "2":
            await add_account()
        elif choice == "3":
            delete_account()
        elif choice == "4":
            sessions = get_sessions()
            if not sessions:
                print("Avval akkaunt qo‘shing!")
                input("Enter...")
                continue

            for i, s in enumerate(sessions, 1):
                print(f"{i}. {s}")

            idx = int(input("Qaysi akkaunt: ")) - 1
            count = int(input("Nechta guruh: "))

            session_path = os.path.join(SESSIONS_DIR, sessions[idx])
            client = TelegramClient(session_path, API_ID, API_HASH)

            await client.start()

            for i in range(1, count + 1):
                await create_single_group(client, i)

            await client.disconnect()
            input("Tayyor. Enter...")

        elif choice == "0":
            break

        else:
            print("Noto‘g‘ri tanlov!")
            input("Enter...")

# ================== START ==================

if __name__ == "__main__":
    asyncio.run(main())
