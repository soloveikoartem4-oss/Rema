import telebot
from telebot import types
import sqlite3
import datetime

# Настройки
TOKEN = '8216214104:AAFBuWMbcouA-dUZFuyRUGDQ1mHunPzX5ZU'  # Замените на ваш токен
ADMIN_ID = 1232239436   # Ваш Telegram ID для получения данных

# Расценки за уровни
LEVEL_PRICES = {
    3: 30, 4: 40, 5: 55, 6: 70, 7: 80, 8: 100, 9: 120,
    10: 130, 11: 150, 12: 175, 13: 190, 14: 220, 15: 320,
    16: 380, 17: 470, 18: 600, 19: 630, 20: 650, 21: 680, 22: 700, 23: 720,24: 750,25: 780, 26: 800, 27: 850, 28: 900, 29: 950, 30: 1000
}

# Множитель для имущества (1 = 30р)
INVENTORY_MULTIPLIER = 30

# Инициализация бота
bot = telebot.TeleBot(TOKEN)

# Инициализация БД
def init_db():
    conn = sqlite3.connect('level_bot.db')
    c = conn.cursor()

    # Таблица заявок
    c.execute('''CREATE TABLE IF NOT EXISTS orders
                 (id INTEGER PRIMARY KEY AUTOINCREMENT,
                  user_id INTEGER,
                  username TEXT,
                  first_name TEXT,
                  user_level INTEGER,
                  inventory_value INTEGER,
                  level_price INTEGER,
                  inventory_price INTEGER,
                  total_price INTEGER,
                  status TEXT DEFAULT 'pending',
                  user_data TEXT,
                  created_date TEXT)''')

    conn.commit()
    conn.close()

init_db()

# Состояния пользователей
user_states = {}

def save_order(user_id, username, first_name, level, inventory, level_price, inventory_price, total_price, user_data=""):
    conn = sqlite3.connect('level_bot.db')
    c = conn.cursor()

    c.execute('''INSERT INTO orders
                 (user_id, username, first_name, user_level, inventory_value,
                  level_price, inventory_price, total_price, user_data, created_date)
                 VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?)''',
              (user_id, username, first_name, level, inventory,
               level_price, inventory_price, total_price, user_data,
               datetime.datetime.now().isoformat()))

    conn.commit()
    conn.close()

def create_keyboard(buttons):
    """Создание клавиатуры с кнопками"""
    keyboard = types.ReplyKeyboardMarkup(resize_keyboard=True, row_width=2)
    keyboard.add(*buttons)
    return keyboard

@bot.message_handler(commands=['start'])
def start_command(message):
    user_id = message.from_user.id
    username = message.from_user.username or ""
    first_name = message.from_user.first_name or ""

    # Сбрасываем состояние пользователя
    user_states[user_id] = {
        'step': 'waiting_for_level',
        'username': username,
        'first_name': first_name
    }

    welcome_text = """👋 Добро пожаловать в бот скупки аккаунтов!

✏️ <b>Напишите в чат свой уровень (от 3 до 30)):</b>

💰 <b>Расценки за уровни:</b>
3 лвл - 30р
4 лвл - 40р
5 лвл - 55р
6 лвл - 70р
7 лвл - 80р
8 лвл - 100р
9 лвл - 120р
10 лвл - 130р
11 лвл - 150р
12 лвл - 175р
13 лвл - 190р
14 лвл - 220р
15 лвл - 320р
16 лвл - 380р
17 лвл - 470р
18 лвл - 600р
19 лвл - 630р
20 лвл - 650р
21 лвл - 680р
22 лвл - 700р
23 лвл - 720р
24 лвл - 750р
25 лвл - 780р
26 лвл - 800р 
27 лвл - 850р
28 лвл - 900р 
29 лвл - 950р
30 лвл - 1000р

<b>Введите ваш уровень:</b>"""

    bot.send_message(user_id, welcome_text, parse_mode='HTML')

@bot.message_handler(commands=['panel', 'admin'])
def panel_command(message):
    """Админ-панель по команде /panel или /admin"""
    print(f"📋 Команда /panel получена от user_id: {message.from_user.id}")
    
    if message.from_user.id != ADMIN_ID:
        bot.send_message(message.chat.id, "❌ У вас нет доступа к этой команде.")
        print(f"❌ Отказано в доступе user_id: {message.from_user.id}")
        return

    print(f"✅ Доступ разрешен для админа: {message.from_user.id}")

    try:
        conn = sqlite3.connect('level_bot.db')
        c = conn.cursor()

        # Получаем общую статистику
        c.execute("SELECT COUNT(*) FROM orders")
        total_orders_result = c.fetchone()
        total_orders = total_orders_result[0] if total_orders_result else 0
        print(f"📊 Всего заявок: {total_orders}")

        c.execute("SELECT COUNT(*) FROM orders WHERE status = 'pending'")
        pending_orders_result = c.fetchone()
        pending_orders = pending_orders_result[0] if pending_orders_result else 0
        print(f"📊 Ожидающих: {pending_orders}")

        c.execute("SELECT SUM(total_price) FROM orders WHERE status = 'pending'")
        total_sum_result = c.fetchone()
        total_sum = total_sum_result[0] if total_sum_result and total_sum_result[0] else 0
        print(f"💰 Общая сумма: {total_sum}р")

        # Получаем последние 5 заявок
        c.execute('''SELECT id, user_id, username, first_name, user_level,
                     total_price, created_date FROM orders
                     WHERE status = 'pending'
                     ORDER BY id DESC LIMIT 5''')
        recent_orders = c.fetchall()
        print(f"📋 Найдено последних заявок: {len(recent_orders)}")

        conn.close()

        # Формируем сообщение для админа
        panel_text = f"""
👑 <b>Админ-панель</b> (бот работает!)

📊 <b>Статистика:</b>
• Всего заявок: {total_orders}
• Ожидают обработки: {pending_orders}
• Общая сумма: {total_sum}р

📋 <b>Последние заявки:</b>
"""

        if recent_orders:
            for order in recent_orders:
                order_id, user_id, username, first_name, user_level, total_price, created_date = order
                panel_text += f"\n📝 <b>Заявка #{order_id}</b>"
                panel_text += f"\n👤 @{username if username else 'скрыт'} | Уровень: {user_level} | {total_price}р"
                try:
                    date_str = datetime.datetime.fromisoformat(created_date).strftime('%d.%m %H:%M') if created_date else created_date[:19]
                except:
                    date_str = created_date[:19] if created_date else "нет даты"
                panel_text += f"\n🕐 {date_str}"
                panel_text += f"\n<code>/view_{order_id}</code>\n"
        else:
            panel_text += "\n📭 Нет активных заявок"

        # Кнопки для управления
        keyboard = types.InlineKeyboardMarkup()
        keyboard.row(
            types.InlineKeyboardButton("🔄 Обновить", callback_data="refresh_panel"),
            types.InlineKeyboardButton("📊 Статистика", callback_data="stats")
        )
        
        if pending_orders > 0:
            keyboard.row(
                types.InlineKeyboardButton("📋 Все ожидающие", callback_data="show_all_pending")
            )

        print("✅ Отправляю панель админу...")
        bot.send_message(message.chat.id, panel_text,
                        reply_markup=keyboard, parse_mode='HTML')
        print("✅ Панель отправлена успешно")

    except sqlite3.Error as e:
        error_msg = f"❌ Ошибка базы данных: {e}"
        print(f"❌ Ошибка БД: {e}")
        bot.send_message(message.chat.id, error_msg)
    except Exception as e:
        error_msg = f"❌ Неожиданная ошибка: {e}"
        print(f"❌ Ошибка: {e}")
        bot.send_message(message.chat.id, error_msg)

@bot.message_handler(commands=['view'])
def view_order_command(message):
    """Просмотр конкретной заявки"""
    if message.from_user.id != ADMIN_ID:
        bot.send_message(message.chat.id, "❌ У вас нет доступа к этой команде")
        return

    try:
        # Извлекаем ID заявки из команды
        command_text = message.text
        if '_' not in command_text:
            bot.send_message(message.chat.id, "Использование: /view_номер_заявки")
            return
        
        order_id = command_text.split('_')[1]
        print(f"👁️ Просмотр заявки #{order_id}")

        conn = sqlite3.connect('level_bot.db')
        c = conn.cursor()

        c.execute('''SELECT * FROM orders WHERE id = ?''', (order_id,))
        order = c.fetchone()

        conn.close()

        if order:
            order_details = f"""
📝 <b>Заявка #{order[0]}</b>

👤 <b>Пользователь:</b>
• ID: {order[1]}
• @{order[2] if order[2] else 'скрыт'} ({order[3]})

📊 <b>Оценка:</b>
• Уровень: {order[4]} ({order[6]}р)
• Имущество: {order[5]} ({order[7]}р)
• Итого: {order[8]}р

📝 <b>Данные аккаунта:</b>
{order[10][:1000]}...

📅 <b>Дата:</b> {order[11][:19]}
🔧 <b>Статус:</b> {order[9]}
            """

            # Кнопки для управления заявкой
            keyboard = types.InlineKeyboardMarkup()
            
            if order[9] == 'pending':
                keyboard.row(
                    types.InlineKeyboardButton("✅ Принять", callback_data=f"accept_{order[0]}"),
                    types.InlineKeyboardButton("❌ Отклонить", callback_data=f"reject_{order[0]}")
                )
            
            keyboard.row(
                types.InlineKeyboardButton("✏️ Написать", url=f"tg://user?id={order[1]}"),
                types.InlineKeyboardButton("🔙 Назад", callback_data="refresh_panel")
            )

            bot.send_message(message.chat.id, order_details,
                           reply_markup=keyboard, parse_mode='HTML')
        else:
            bot.send_message(message.chat.id, f"❌ Заявка #{order_id} не найдена")

    except Exception as e:
        print(f"❌ Ошибка просмотра заявки: {e}")
        bot.send_message(message.chat.id, f"❌ Ошибка при просмотре заявки: {str(e)[:100]}")

@bot.message_handler(func=lambda message: True)
def handle_messages(message):
    user_id = message.from_user.id
    
    # Если это команда /panel, она уже обработана выше
    if message.text and message.text.startswith('/'):
        if message.text.startswith('/panel') or message.text.startswith('/admin'):
            # Уже обработано выше, ничего не делаем
            return
        elif message.text.startswith('/view_'):
            # Уже обработано выше, ничего не делаем
            return
        else:
            # Другие команды - отправляем стандартное сообщение
            bot.send_message(user_id, "❌ Неизвестная команда. Используйте /start")
            return

    # Проверяем кнопки
    if message.text in ["✅ Я согласен", "❌ Я не согласен"]:
        handle_agreement(message)
        return

    # Проверяем состояние пользователя
    if user_id not in user_states:
        bot.send_message(user_id, "Пожалуйста, начните с команды /start")
        return

    state = user_states[user_id]

    if state['step'] == 'waiting_for_level':
        handle_level_input(message, user_id)

    elif state['step'] == 'waiting_for_inventory':
        handle_inventory_input(message, user_id)

    elif state['step'] == 'waiting_for_data':
        handle_user_data(message, user_id)

def handle_level_input(message, user_id):
    """Обработка ввода уровня"""
    try:
        level = int(message.text.strip())

        # Проверяем допустимый диапазон уровня
        if level < 3 or level > 30:
            bot.send_message(user_id, "❌ Уровень должен быть от 3 до 30. Попробуйте снова:")
            return

        # Получаем цену за уровень
        if level in LEVEL_PRICES:
            level_price = LEVEL_PRICES[level]
        else:
            # Если уровень выше 30, используем максимальную цену
            level_price = LEVEL_PRICES[21]

        # Сохраняем данные в состоянии
        user_states[user_id]['level'] = level
        user_states[user_id]['level_price'] = level_price
        user_states[user_id]['step'] = 'waiting_for_inventory'

        bot.send_message(user_id,
                        f"✅ <b>Уровень {level}</b>\n"
                        f"💰 <b>Цена за уровень:</b> {level_price}р\n\n"
                        f"📦 <b>На сколько оценишь свое имущество (с балансом):</b>\n\n"
                        f"<i>Напишите цифру:</i>\n"
                        f"• 5 = 150р\n"
                        f"• 10 = 300р\n"
                        f"• и т.д. (умножается на 30)\n\n"
                        f"<b>Введите оценку имущества:</b>",
                        parse_mode='HTML')

    except ValueError:
        bot.send_message(user_id, "❌ Пожалуйста, введите число (например: 5, 10, 15 и т.д.):")

def handle_inventory_input(message, user_id):
    """Обработка ввода оценки имущества"""
    try:
        inventory_value = int(message.text.strip())

        # Получаем данные из состояния
        level = user_states[user_id]['level']
        level_price = user_states[user_id]['level_price']

        # Рассчитываем цену за имущество
        inventory_price = inventory_value * INVENTORY_MULTIPLIER

        # Общая цена
        total_price = level_price + inventory_price

        # Сохраняем в состоянии
        user_states[user_id]['inventory_value'] = inventory_value
        user_states[user_id]['inventory_price'] = inventory_price
        user_states[user_id]['total_price'] = total_price

        # Отправляем итоговую оценку
        result_text = f"""
📊 <b>ИТОГОВАЯ ОЦЕНКА</b>

🎮 <b>Ваш уровень:</b> {level}
💰 <b>Цена за уровень:</b> {level_price}р

📦 <b>Оценка имущества:</b> {inventory_value}
💰 <b>Цена за имущество:</b> {inventory_price}р
<i>({inventory_value} × {INVENTORY_MULTIPLIER}р)</i>

💵 <b>ОБЩАЯ СТОИМОСТЬ:</b> <u>{total_price}р</u>
------------------------
✅ <b>Вы согласны с оценкой?</b>
        """

        # Создаем клавиатуру с кнопками
        keyboard = create_keyboard(["✅ Я согласен", "❌ Я не согласен"])

        bot.send_message(user_id, result_text,
                        reply_markup=keyboard, parse_mode='HTML')

        # Обновляем состояние
        user_states[user_id]['step'] = 'waiting_for_agreement'

    except ValueError:
        bot.send_message(user_id, "❌ Пожалуйста, введите число (например: 5, 10, 15 и т.д.):")

def handle_agreement(message):
    user_id = message.from_user.id

    if user_id not in user_states:
        bot.send_message(user_id, "Пожалуйста, начните с команды /start")
        return

    if user_states[user_id]['step'] != 'waiting_for_agreement':
        bot.send_message(user_id, "❌ Сначала завершите оценку аккаунта.")
        return

    if message.text == "✅ Я согласен":
        # Спрашиваем данные пользователя
        data_request = """
📝 <b>Вы согласились с оценкой!</b>

<b>Скиньте свои данные боту:</b>

<i>Отправьте одним сообщением:</i>
1) Ник
2) Сервер
3) Пароль
4) Пин-код (если есть)

1) реквизиты
2) банк
ЕСЛИ ЗВЕЗДАМИ ТО ОТПРАВЬТЕ
1) юзернейм
2) звезды
ЕСЛИ КРИПТОЙ ТО ОТПРАВЬТЕ
1)юзернейм
2) крипта

ПРИМЕР:
        1)Leva_Seva
        2) #57 Orenburg
        3) Wasya12345
        4) нет
        
        1) @damnattack
        2) звезды
      
        """

        bot.send_message(user_id, data_request,
                        reply_markup=types.ReplyKeyboardRemove(), parse_mode='HTML')

        # Обновляем состояние
        user_states[user_id]['step'] = 'waiting_for_data'

    else:  # "❌ Я не согласен"
        # Предлагаем начать заново
        restart_text = """
❌ <b>Вы не согласились с оценкой.</b>

Хотите начать оценку заново с другими параметрами?

Нажмите /start для новой оценки.
        """

        bot.send_message(user_id, restart_text,
                        reply_markup=types.ReplyKeyboardRemove(), parse_mode='HTML')

        # Очищаем состояние
        if user_id in user_states:
            del user_states[user_id]

def handle_user_data(message, user_id):
    """Обработка данных пользователя"""
    user_data = message.text.strip()

    if len(user_data) < 10:
        bot.send_message(user_id, "❌ Пожалуйста, отправьте более подробную информацию об аккаунте.")
        return

    # Получаем данные из состояния
    state = user_states[user_id]
    level = state['level']
    inventory_value = state['inventory_value']
    level_price = state['level_price']
    inventory_price = state['inventory_price']
    total_price = state['total_price']
    username = state['username']
    first_name = state['first_name']

    try:
        # Сохраняем заявку в БД
        save_order(user_id, username, first_name, level, inventory_value,
                  level_price, inventory_price, total_price, user_data)

        # Отправляем подтверждение пользователю
        confirmation = f"""
✅ <b>Ваши данные получены!</b>

💰 <b>Предложенная цена:</b> {total_price}р

⏳ <b>Администратор переведет деньги/звезды/крипту в ближайшее время для завершения сделки.</b>

<i>Спасибо за использование нашего сервиса!</i>
        """

        bot.send_message(user_id, confirmation, parse_mode='HTML')

        # Отправляем уведомление администратору
        admin_message = f"""
🆕 <b>НОВАЯ ЗАЯВКА</b>

👤 <b>Пользователь:</b> @{username} ({first_name})
🆔 <b>ID:</b> {user_id}

📊 <b>Детали оценки:</b>
• Уровень: {level} ({level_price}р)
• Имущество: {inventory_value} ({inventory_price}р)
• Итого: {total_price}р

📝 <b>Данные аккаунта:</b>
{user_data}

📅 <b>Дата:</b> {datetime.datetime.now().strftime('%d.%m.%Y %H:%M')}
        """

        bot.send_message(ADMIN_ID, admin_message, parse_mode='HTML')

        # Очищаем состояние
        if user_id in user_states:
            del user_states[user_id]

    except Exception as e:
        print(f"❌ Ошибка сохранения заявки: {e}")
        bot.send_message(user_id, "❌ Произошла ошибка при сохранении данных. Попробуйте позже.")

@bot.callback_query_handler(func=lambda call: True)
def callback_handler(call):
    """Обработка нажатий кнопок в админ-панели"""
    try:
        print(f"🔘 Callback получен: {call.data} от user_id: {call.from_user.id}")
        
        if call.from_user.id != ADMIN_ID:
            bot.answer_callback_query(call.id, "❌ У вас нет прав для этого действия")
            return
        
        if call.data == "refresh_panel":
            # Обновляем панель
            bot.answer_callback_query(call.id, "🔄 Панель обновлена")
            panel_command(call.message)

        elif call.data == "stats":
            # Показываем статистику
            bot.answer_callback_query(call.id, "📊 Загружаем статистику...")
            show_stats(call.message)

        elif call.data == "show_all_pending":
            # Показываем все ожидающие заявки
            bot.answer_callback_query(call.id, "📋 Загружаем ожидающие заявки...")
            show_all_pending_orders(call.message)

        elif call.data.startswith("accept_"):
            order_id = call.data.split("_")[1]
            update_order_status(order_id, "accepted", call)

        elif call.data.startswith("reject_"):
            order_id = call.data.split("_")[1]
            update_order_status(order_id, "rejected", call)

        bot.answer_callback_query(call.id)

    except Exception as e:
        print(f"❌ Ошибка в callback: {e}")
        bot.answer_callback_query(call.id, "❌ Ошибка")

def show_stats(message):
    """Показать статистику"""
    try:
        conn = sqlite3.connect('level_bot.db')
        c = conn.cursor()

        # Детальная статистика
        c.execute('''SELECT
                     COUNT(*) as total,
                     SUM(CASE WHEN status = 'pending' THEN 1 ELSE 0 END) as pending,
                     SUM(CASE WHEN status = 'accepted' THEN 1 ELSE 0 END) as accepted,
                     SUM(CASE WHEN status = 'rejected' THEN 1 ELSE 0 END) as rejected,
                     SUM(total_price) as total_sum,
                     AVG(total_price) as avg_price
                     FROM orders''')

        stats = c.fetchone()

        conn.close()

        stats_text = f"""
📈 <b>Детальная статистика</b>

📊 <b>Заявки:</b>
• Всего: {stats[0] or 0}
• Ожидают: {stats[1] or 0}
• Приняты: {stats[2] or 0}
• Отклонены: {stats[3] or 0}

💰 <b>Финансы:</b>
• Общая сумма: {stats[4] or 0:.2f}р
• Средняя цена: {stats[5] or 0:.2f}р
        """

        # Кнопка для возврата
        keyboard = types.InlineKeyboardMarkup()
        keyboard.add(
            types.InlineKeyboardButton("🔙 Назад в панель", callback_data="refresh_panel")
        )

        bot.send_message(message.chat.id, stats_text, 
                        reply_markup=keyboard, parse_mode='HTML')

    except Exception as e:
        bot.send_message(message.chat.id, f"❌ Ошибка статистики: {e}")

def show_all_pending_orders(message):
    """Показать все ожидающие заявки"""
    try:
        conn = sqlite3.connect('level_bot.db')
        c = conn.cursor()

        c.execute('''SELECT id, user_id, username, user_level, total_price, 
                     created_date FROM orders 
                     WHERE status = 'pending'
                     ORDER BY id DESC''')
        
        pending_orders = c.fetchall()

        conn.close()

        if pending_orders:
            orders_text = f"""
⏳ <b>Все ожидающие заявки ({len(pending_orders)})</b>
"""
            for order in pending_orders:
                order_id, user_id, username, user_level, total_price, created_date = order
                orders_text += f"\n📝 <b>Заявка #{order_id}</b>"
                orders_text += f"\n👤 @{username if username else 'скрыт'} | Уровень: {user_level} | {total_price}р"
                orders_text += f"\n🕐 {created_date[:19] if created_date else 'нет даты'}"
                orders_text += f"\n<code>/view_{order_id}</code>\n"
            
            # Кнопка для возврата
            keyboard = types.InlineKeyboardMarkup()
            keyboard.add(
                types.InlineKeyboardButton("🔙 Назад в панель", callback_data="refresh_panel")
            )
            
            bot.send_message(message.chat.id, orders_text, 
                           reply_markup=keyboard, parse_mode='HTML')
        else:
            bot.send_message(message.chat.id, 
                           "✅ Нет ожидающих заявок! Все заявки обработаны.",
                           parse_mode='HTML')

    except Exception as e:
        bot.send_message(message.chat.id, f"❌ Ошибка: {str(e)[:100]}")

def update_order_status(order_id, status, call):
    """Обновление статуса заявки"""
    try:
        conn = sqlite3.connect('level_bot.db')
        c = conn.cursor()

        # Обновляем статус
        c.execute("UPDATE orders SET status = ? WHERE id = ?", (status, order_id))

        # Получаем данные заявки
        c.execute("SELECT user_id, total_price FROM orders WHERE id = ?", (order_id,))
        order = c.fetchone()

        conn.commit()
        conn.close()

        if order:
            user_id = order[0]
            price = order[1]

            # Уведомляем пользователя
            if status == "accepted":
                user_msg = f"""
✅ <b>Ваша заявка #{order_id} принята!</b>

💰 <b>Цена:</b> {price}р

💬 <b>С вами скоро свяжется администратор для завершения сделки.</b>
                """
            else:
                user_msg = f"""
❌ <b>Ваша заявка #{order_id} отклонена.</b>

📞 <b>Для уточнения деталей свяжитесь с администратором.</b>
                """

            try:
                bot.send_message(user_id, user_msg, parse_mode='HTML')
            except:
                print(f"Не удалось уведомить пользователя {user_id}")

            bot.answer_callback_query(call.id, f"✅ Заявка #{order_id} {'принята' if status == 'accepted' else 'отклонена'}")
            
            # Обновляем сообщение
            view_order_command(call.message)

    except Exception as e:
        print(f"❌ Ошибка обновления статуса: {e}")
        bot.answer_callback_query(call.id, "❌ Ошибка обновления статуса")

# Добавим тестовую команду для проверки
@bot.message_handler(commands=['test', 'ping'])
def test_command(message):
    """Тестовая команда для проверки работы бота"""
    bot.send_message(message.chat.id, f"✅ Бот работает!\nВаш ID: {message.from_user.id}\nАдмин ID: {ADMIN_ID}")

# Запуск бота
print("=" * 60)
print("🤖 Бот оценки аккаунтов запущен...")
print(f"👑 Админ ID: {ADMIN_ID}")
print("📋 Админ-панель: /panel или /admin")
print("🔧 Тестовая команда: /test")
print("=" * 60)

try:
    bot.polling(none_stop=True, interval=0, timeout=60)
except Exception as e:
    print(f"❌ Ошибка: {e}")
