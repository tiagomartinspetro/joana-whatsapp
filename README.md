from flask import Flask, request, jsonify
import requests
import os

app = Flask(__name__)

# UltraMsg API settings (troque para seu token e ID)
ULTRAMSG_TOKEN = os.getenv("ULTRAMSG_TOKEN", "COLOQUE_SEU_TOKEN_AQUI")
ULTRAMSG_INSTANCE = os.getenv("ULTRAMSG_INSTANCE", "COLOQUE_SEU_INSTANCE_ID")

ULTRA_URL = f"https://api.ultramsg.com/{ULTRAMSG_INSTANCE}/messages/chat"

def send_message(to, text):
    payload = {
        "token": ULTRAMSG_TOKEN,
        "to": to,
        "body": text
    }
    requests.post(ULTRA_URL, data=payload)


# ====================================================
#               SCRIPT DA JOANA
# ====================================================

def joana_responder(msg, nome_cliente):
    msg_lower = msg.lower()

    # 1 — Saudação inicial
    if msg_lower in ["oi", "ola", "olá", "bom dia", "boa tarde", "boa noite"]:
        if nome_cliente:
            return f"Olá {nome_cliente}, meu nome é Joana e estou aqui pra te ajudar hoje. Como posso te ajudar?"
        else:
            return "Olá, meu nome é Joana. Irei te ajudar hoje. Qual é seu nome?"

    # 2 — O cliente informa o nome
    if msg_lower.startswith("meu nome é") or msg_lower.startswith("me chamo") or len(msg.split()) == 1 and msg.isalpha():
        nome = msg.split()[-1].capitalize()
        return f"Prazer, {nome}! Como posso te ajudar?"

    # 3 — Pergunta por orquídea
    if "orquidea" in msg_lower or "orquídea" in msg_lower:
        return "Temos sim 😊 Vou te enviar o link para você ver certinho:\nhttps://www.floresdapraca.com.br/orquideas\nClica pra ver se é o que você procura."

    # 4 — Cliente pede para verificar cores
    if "cor" in msg_lower or "cores" in msg_lower:
        return "Claro, vou conferir aqui com a produção e já te retorno."

    # 5 — Cliente pergunta se já conseguiu
    if "conseguiu" in msg_lower or "viu isso" in msg_lower:
        return "Oi! Estou aqui sim, já pedi as fotos pra produção. Eles estão terminando um atendimento lá no salão, mas já me enviam."

    # 6 — Cliente reclama da demora
    if "demora" in msg_lower:
        return "Peço desculpas pela demora. Já estou verificando o que está acontecendo e pedi prioridade lá para o pessoal da produção."

    # 7 — Cliente pergunta sobre finalizar pedido com a Joana
    if "pode fechar por aqui" in msg_lower or "fechar com você" in msg_lower or "posso comprar com você" in msg_lower:
        return "Claro que pode 😊 Posso finalizar com você por aqui sim."

    # 8 — Pergunta sobre entrega
    if "entrega" in msg_lower:
        return "Realizamos entregas sim! Para onde seria?"

    # 9 — Mensagem para cartão
    if "mensagem" in msg_lower or "cartão" in msg_lower:
        return "Claro! Pode me enviar o texto do cartão 😊"

    # 10 — Encerramento amigável
    if "obrigado" in msg_lower or "obrigada" in msg_lower:
        return "Eu que agradeço! Qualquer coisa é só chamar 💚"

    # Padrão
    return "Certo! Me explica um pouquinho melhor pra eu te ajudar da melhor forma 😊"


# ====================================================
#           WEBHOOK DE RECEBIMENTO
# ====================================================

@app.route("/webhook", methods=["POST"])
def webhook():
    data = request.json

    try:
        msg = data["body"]
        sender = data["from"]
    except:
        return jsonify({"status": "ignored"})

    resposta = joana_responder(msg, None)

    if resposta:
        send_message(sender, resposta)

    return jsonify({"status": "success"})


@app.route("/", methods=["GET"])
def home():
    return "Joana WhatsApp Assistant is running!"

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
