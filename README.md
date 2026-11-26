# 🎙️ malagasy-voice-bookkeeper

Assistant comptable vocal pour les marchands informels de Madagascar. Le marchand parle en malgache, l'IA enregistre automatiquement ses ventes, dépenses et crédits clients (*trosa*).

## Le problème

Beaucoup de petits commerçants (épiciers, vendeurs de marché, etc.) ne tiennent aucune comptabilité : écrire et calculer prend du temps, et les outils existants ne parlent pas malgache. Résultat : ils ne savent pas s'ils gagnent de l'argent, ni qui leur doit quoi.

## Ce que fait le projet

1. Le marchand enregistre un message vocal en malgache (ou mélange malgache-français).
2. L'IA comprend l'audio et extrait les transactions.
3. Le système renvoie un résumé clair à valider.
4. Les données sont stockées : ventes, dépenses, stocks, crédits.

**Exemple**

> 🎤 « Nividy menaka 10 litatra 85 000 ariary, dia nahalafo vary 15 kilao tamin'ny 3 200 ariary ny kilao, dia nisy nitrosa mofo 2 000 ariary i Rakoto. »

| Type | Détail | Montant |
|------|--------|---------|
| Dépense | Huile, 10 L | -85 000 Ar |
| Recette | Riz, 15 kg | +48 000 Ar |
| Crédit (trosa) | Rakoto, pain | 2 000 Ar |
| **Solde du jour** | | **-37 000 Ar** |

Le marchand peut aussi poser des questions à l'oral :
- « Firy ny vola miditra androany ? » (Combien est entré aujourd'hui ?)
- « Iza avy no mbola manana trosa amiko ? » (Qui me doit encore de l'argent ?)

## Particularités locales

- Reconnaissance des unités locales : *kapoaka*, *daba*, *garaba*, *sac*…
- Conversion automatique Franc malgache (FMG) → Ariary
- Validation rapide (Oui / Non) pour pallier le bruit des marchés
- Audio compressé pour limiter la consommation de data

## Architecture

```
Audio (app mobile / bot WhatsApp-Messenger)
        ↓
API IA multimodale (Gemini) → JSON structuré
        ↓
Backend (FastAPI / Node.js) → PostgreSQL / Supabase
        ↓
Résumé texte ou vocal
```

## Format de sortie (exemple)

```json
{
  "type": "vente",
  "produit": "vary",
  "quantite": 15,
  "unite": "kg",
  "montant_ariary": 48000
}
```

## Feuille de route

- [ ] Script de test : audio malgache → JSON
- [ ] Prompt système (unités locales, FMG/Ariary, trosa)
- [ ] Interface minimale (bouton « Enregistrer » + liste du jour)
- [ ] Test terrain avec des commerçants d'Antananarivo
- [ ] Questions vocales (solde, dettes clients)
- [ ] Retour vocal en malgache

## Installation

*À venir.*

## Contribuer

Les contributions sont les bienvenues, surtout de la part de locuteurs malgaches pour enrichir les exemples de phrases et le vocabulaire commercial.

## Licence

MIT
