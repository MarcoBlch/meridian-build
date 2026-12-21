# Lot programmé 14/12/2026 au 06/01/2027 (go Marco du 11/12, rien de publié)

Branche `drafts/2026-12-planned`, non mergée. Les articles sont déjà dans `src/content/blog/` avec `draft: true` (exclus du build, du RSS et des tags), l'image OG dans `public/og/`, le fichier dev.to dans `cross-posts/<date>/`. Même jour sur le site et sur dev.to.

## Calendrier

| Date | Slug | Titre | Requête cible | Statut |
|---|---|---|---|---|
| lun 14/12 | sell-a-gift-of-your-app-with-stripe-checkout | How to Sell Your App as a Gift With Stripe Checkout: One Payment, One Link, the Recipient Activates It | « sell a gift of my app with stripe checkout » / « stripe gift card saas » | publié 14/12 (site + dev.to 5260538) |
| mer 16/12 | switch-from-subscription-to-one-time-payments-stripe | Switching From a Subscription to One-Time Payments in Stripe: What I Changed in the Code | « switch from subscription to one-time payment stripe » | publié 16/12 (avancé du 23/12, site + dev.to 5280893) |
| ven 18/12 | faceless-youtube-channel-that-does-not-look-ai-generated | How to Make a Faceless YouTube Channel That Doesn't Look AI-Generated: Two of My Channels Had the Same Template | « faceless youtube channel looks ai generated » | publié 18/12 (site + dev.to 5301211) |
| lun 21/12 | refresh-old-seasonal-pages-instead-of-new-ones | Seasonal SEO Two Weeks Before Christmas: Refresh the Old Pages Instead of Writing New Ones | « refresh old blog post or write new one seasonal seo » | publié 21/12 (site + dev.to 5325885, https://dev.to/marcoblch/seasonal-seo-two-weeks-before-christmas-refresh-the-old-pages-instead-of-writing-new-ones-2fig, canonical vérifiée), intro corrigée (impressions présentes, requêtes invisibles) |
| mer 23/12 | where-do-replies-to-transactional-emails-go | Where Do Replies to Your Transactional Emails Go? Two Addresses on My Site Did Not Exist | « where do replies to transactional emails go » / « reply-to address does not exist » | décalé du 16/12 : seulement si les redirections contact@/privacy@ de FastPass sont confirmées |
| lun 28/12 | detect-voice-drift-in-text-to-speech-speaker-similarity | How to Detect Voice Drift in Text-to-Speech: Speaker Similarity Every 30 Seconds With WavLM | « detect voice drift text to speech » / « speaker similarity wavlm » | programmé |
| mer 30/12 | tts-repeating-words-check-each-line-with-whisper | Text-to-Speech Repeating or Skipping Words? Check Every Line With Whisper and Regenerate It | « tts repeating words » / « chatterbox repeating words » | programmé |
| lun 04/01 | sell-a-chrome-extension-license-with-stripe-checkout | How to Sell a Chrome Extension License With Stripe Checkout: One Payment, a Key Shown Once, a Price That Climbs | « sell chrome extension license stripe » | programmé, 1 point à vérifier |
| mer 06/01 | active-storage-variants-keep-the-original-filename | Active Storage Variants Keep the Original Filename: How My Sample Data Grew to 6 Million Rows | « active storage variant same filename » / « active storage query original blobs only » | REMPLACEMENT proposé, à valider par Marco |

Sujet 9 d'origine (« la box a donné une nouvelle adresse au serveur et a cassé l'appli : bail fixe et redirection de ports ») : NON rédigé. Aucune matière vérifiable trouvée (ni mémoire, ni notes, ni sessions ; seule trace : l'IP locale du serveur a changé depuis février, sans trace de ce qui a cassé ni de la correction). L'archive Perplexity n'a pas été ouverte (privée, lecture sur demande de Marco seulement). Remplacement rédigé à la même date : l'incident Active Storage du 07/12 (commit d9375af, matière solide). Si Marco veut garder le sujet box, il faut qu'il raconte l'incident (quelle appli, quel symptôme, ce qu'il a réglé dans la box).

## Publication, le jour J (pour chaque article)

1. Sur master : copier `src/content/blog/<slug>.md` et `public/og/<slug>.png` depuis cette branche (`git checkout drafts/2026-12-planned -- <les 2 chemins>`), retirer la ligne `draft: true`.
2. `nice -n 19 npm run build`, commit, push, vérifier l'URL live (`?cb=$RANDOM`).
3. dev.to : `cross-posts/<date>/<slug>.devto.md` (published: false à passer à true au moment voulu), vérifier le canonical après publication.
4. Marquer PUBLISHED dans EDITORIAL_PLAN.md.

Les liens internes vers des articles du lot pointent toujours vers un article publié avant (23/12 vers 14/12, 30/12 vers 28/12, 21/12 vers 14/12). Ne pas changer l'ordre sans les revoir.

## À vérifier avant publication

- 23/12 (FastPass, adresses, décalé du 16/12) : à ne publier que si les redirections contact@/privacy@ de FastPass sont confirmées. L'article présente les deux redirections contact@ et privacy@ vers info@ comme LA correction, sans dire qu'elle est faite. Le 10/12 elle était proposée à Marco, pas confirmée. Si elle est faite, on peut ajouter « done, and a test email arrived ». Les fonctions refund/timeout envoient toujours depuis noreply@resend.dev (code au 11/12) : vérifier avant de publier si ça a changé.
- 21/12 (Noël) : remplir la section RÉSULTATS avec la mesure GSC du 18/12 (même fenêtre que le tableau + semaine depuis le rafraîchissement). La branche Outfit `blog-xmas-refresh-dec11` n'était pas en prod le 11/12 : mettre la vraie date de mise en ligne et de demande d'indexation. Les chiffres « avant » (2 impr., 3 impr., 43 impr. + 1 clic pos. 4,8, pos. 4 à 27) viennent du relevé GSC du 10/12 (fenêtre 10/11 au 07/12). Le fichier dev.to a la même section à remplir.
- 04/01 (extension) : l'article dit que l'extension attend sa fiche Chrome Web Store et que le bouton d'achat est caché. Si elle est en ligne avant, adapter l'avant-dernier paragraphe (et ne donner aucun chiffre de ventes, ni le palier atteint).
- 06/01 (remplacement) : l'article dit que le ménage des lignes en trop n'est pas fait et que le rattrapage des vignettes reste à l'arrêt. Vérifier l'état le jour J (le ménage attend le « ok ménage » de Marco).
- 28/12 (voix) : les clones mentionnés sont uniquement « my own voice » (Marco). Aucune personne réelle nommée.

## Règles respectées

Pas de tiret cadratin, demi-cadratin ni « -- » ; pas d'_emphase_ ; rien sur le trading ni les cryptos ; aucun secret, IP, e-mail personnel ni numéro ; aucun chiffre de ventes, de payeurs ni de créateurs ; FastPass : ni fraude, ni inscrit suspect, ni « 0 créateur » ; chaînes YouTube non nommées, aucun lien vers elles.
