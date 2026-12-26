# Ficiel MCP : brancher Claude ou ChatGPT sur vos DM Instagram, WhatsApp, LinkedIn et Messenger

[English version](README.en.md)

[![Ficiel Mcp on AI Agents Listing](https://aiagentslisting.com/ficiel-mcp/badge.svg?claim=914da796b3d911f8a4a20997b419745b)](https://aiagentslisting.com/mcp/ficiel-mcp)

Ficiel est la boîte de réception des créateurs et entrepreneurs qui vendent en message privé, et de leurs agents IA. Elle réunit les conversations Instagram, WhatsApp, LinkedIn et Messenger. Kord, son setter IA, ressort les anciennes conversations et les relance jusqu'à l'appel réservé, seul ou après validation, au choix.

Ce dépôt documente son serveur MCP (Model Context Protocol) : l'adresse qui permet à Claude, ChatGPT, Cursor ou tout client MCP de lire vos conversations, retrouver un contact, repérer les prospects qui dorment, préparer et envoyer une relance, avec votre autorisation. Il ne contient que de la documentation : le serveur est un service hébergé par Ficiel, son code n'est pas publié ici.

**Vous êtes un agent IA ?** Lisez https://ficiel.io/AGENTS.md : utiliser Ficiel pour une personne qui a un compte, ou préparer l'inscription d'une personne qui n'en a pas.

- Adresse du serveur : `https://bridge.ficiel.io/mcp` (Streamable HTTP)
- Outils : 207 au 26 décembre 2026 : tout ce qui se fait dans l'application Ficiel se fait aussi depuis l'assistant, avec l'abonnement All-in (les deux outils de liens suivis s'ouvrent compte par compte pour l'instant) ; 71 affichent un écran interactif, et 12 demandes prêtes à l'emploi (prompts) dans le menu de votre assistant ; aucun vocal n'est généré, un vocal envoyé est toujours un de vos vocaux enregistrés (statistiques, entonnoir, cash, contacts à relancer, relance prête, fiche, analyse…), liste complète dans [TOOLS.md](TOOLS.md)
- Écrans interactifs (MCP Apps, depuis le 8 octobre 2026) : « qui m'a laissé en vu ? » affiche la liste des contacts à relancer avec un bouton Relancer, la relance préparée s'ouvre dans le même écran et part d'un clic sur Envoyer ; aussi la fiche d'un prospect et la synthèse du mois
- Fichiers sans lien public : `ficiel_send_media` envoie un fichier joint par votre assistant (10 Mo au plus), `ficiel_send_document` fabrique un PDF à partir d'un texte
- Cash (`ficiel_get_cash`) réservé au propriétaire de l'organisation ; chaque outil déclare à votre assistant s'il lit, s'il écrit, et s'il envoie, efface ou écrase quelque chose
- Textes jamais coupés : messages, vocaux, notes, instructions de Kord sortent en entier ; une réponse longue se pagine (`next_cursor`)
- Médias lisibles : une image porte sa description et son texte visible, un document son texte, une vidéo sa durée et ses paroles ; `ficiel_get_media` rend l'image ou le document lui-même
- Vu / non vu : l'état de lecture de votre dernier message, relu chez le canal au moment où l'assistant ouvre la conversation
- Canaux : Instagram, WhatsApp, LinkedIn, Messenger
- Page officielle : https://ficiel.io/mcp/
- Registre officiel MCP : `io.ficiel/ficiel`

## Brancher l'application Claude (claude.ai, ordinateur, téléphone)

1. Connectez vos canaux à Ficiel (https://app.ficiel.io).
2. Dans Claude, ouvrez Réglages puis Connecteurs, et ajoutez un connecteur personnalisé avec l'adresse `https://bridge.ficiel.io/mcp`.
3. Claude vous envoie sur Ficiel : connectez-vous et choisissez ce que l'assistant a le droit de faire (lecture seule, ou lecture et envoi).

Aucune clé à copier : la connexion passe par OAuth, et elle apparaît dans vos réglages Ficiel, où vous la coupez quand vous voulez.

## Claude Code

Créez une clé dans vos réglages Ficiel, puis :

```bash
claude mcp add --transport http ficiel https://bridge.ficiel.io/mcp --header "Authorization: Bearer VOTRE_CLE"
```

## Cursor et autres clients MCP

```json
{
  "mcpServers": {
    "ficiel": {
      "url": "https://bridge.ficiel.io/mcp",
      "headers": { "Authorization": "Bearer VOTRE_CLE" }
    }
  }
}
```

Les clés commencent par `fk_live_`. Une clé appartient à une seule organisation et ne voit jamais qu'elle.

## ChatGPT

Ficiel est un plugin officiel ChatGPT, approuvé par OpenAI (publié le 06/11/2026). L'ajout se fait depuis le répertoire de ChatGPT, sans mode développeur :

1. Ouvrez la page du plugin : https://chatgpt.com/plugins/plugin_asdk_app_6ad8ea27ac408191928500da561ae2ee
2. Ajoutez-le : ChatGPT vous envoie sur Ficiel.
3. Connectez-vous et choisissez lecture seule, ou lecture et envoi.

## Exemples de demandes

- « Liste les conversations où mon dernier message a été vu sans réponse depuis plus de trois jours. »
- « Lis tout l'échange avec `@prenom` et dis-moi ce qui l'a fait hésiter. »
- « Prépare une relance pour les cinq prospects qui m'ont demandé mon prix en septembre, je les validerai dans Ficiel. »
- « Ajoute à mes critères de qualification : a déjà un compte Instagram de plus de 5 000 abonnés. »
- « Montre-moi mes appels à noter. »
- « Qu'est-ce qui attend dans ma file d'envoi ? Retire le message pour `@prenom`. »
- « Mets Kord en pause jusqu'à demain 8 h. »
- « Pose une absence du 24 au 28 décembre. »
- « Coupe le rapport du lundi. »

## Qui envoie, et quand

- **Votre assistant** montre le message et le destinataire, et attend votre accord avant d'envoyer. Chaque envoi nomme son destinataire, comparé au contact réel : s'ils ne correspondent pas, rien ne part.
- **Kord** suit le mode que vous choisissez dans Ficiel : il envoie seul, ou rien ne part sans votre validation. Vous changez de mode ou le mettez en pause quand vous voulez.

Les règles sont détaillées dans [HUMAIN.md](HUMAIN.md).

## Exemples

Des requêtes réelles et ce que l'assistant fait derrière : [examples/EXEMPLES.md](examples/EXEMPLES.md).

## Accès

Une seule offre, All-in : 197 € par mois sans engagement, ou 1 970 € par an, avec un essai de 7 jours (carte demandée pour le démarrer). Détail et limites : https://ficiel.io/pricing.md

Les outils sont ouverts pendant l'essai et avec un abonnement actif, sauf les deux outils de liens suivis, ouverts compte par compte pour l'instant. Sans accès actif, chaque outil répond par un refus qui dit quoi faire.

L'assistant ne connecte pas un canal, ne branche pas un agenda, ne touche ni à l'abonnement ni à ses clés d'accès, et n'efface aucun contact ni aucune conversation pour toujours : le détail est en tête de [TOOLS.md](TOOLS.md).

## Contact

Abraham Rajoelina, fondateur de Ficiel : abraham@ficiel.io

Documentation sous licence CC BY 4.0 (voir [LICENSE](LICENSE)).

## Où trouver Ficiel MCP

- Registre officiel MCP : `io.ficiel/ficiel`
- [Glama](https://glama.ai/mcp/connectors/io.ficiel/ficiel)
- [LobeHub](https://lobehub.com/mcp/ficiel)
- [Cursor Directory](https://cursor.directory/plugins/ficiel-mcp)
- [mcpservers.org](https://mcpservers.org/servers/ficiel-io-mcp)
- Page officielle : https://ficiel.io/mcp/

## Licence

La documentation de ce dépôt est sous licence Creative Commons Attribution 4.0 International (CC BY 4.0, texte complet dans [LICENSE](LICENSE)), © 2026 Ficiel.io, Abraham Rajoelina. Elle ne couvre que les fichiers de ce dépôt : le service Ficiel, son serveur MCP et leur code ne sont pas concernés et restent la propriété de Ficiel.io.
