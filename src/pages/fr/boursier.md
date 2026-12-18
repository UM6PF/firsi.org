---
layout: pages/boursier.liquid
title: Boursiers | FIRSI
seo:
  description: "Lycéens, élèves de classes préparatoires, étudiants à l'UM6P et dans les grandes écoles d'ingénieurs : découvrez les boursiers de la FIRSI et les établissements où ils étudient."
breadcrumb:
  current: Boursiers
hero:
  etiquette: Boursiers
  titre:
    avant: Des talents qui
    valeur: ouvrent la voie
    apres: ""
  texte: "Lycéens, élèves de classes préparatoires, étudiants à l'UM6P ou dans les grandes écoles d'ingénieurs au Maroc et en France : les boursiers de la FIRSI ont en commun l'excellence et la détermination. Sélectionnés pour leur mérite et soutenus lorsque leurs ressources ne suffisent pas, ils construisent des parcours d'exception et ouvrent la voie à ceux qui les suivent."
# Carte des établissements : masquée (afficher: false) en attendant la liste des écoles par boursier.
# Programmes : lycees, um6p, gef, gem.
carte:
  afficher: false
  titre:
    avant: Où étudient
    valeur: nos boursiers
    apres: ""
  texte: "Du lycée aux grandes écoles d'ingénieurs, nos boursiers étudient dans des établissements d'excellence, au Maroc comme en France. Explorez la carte par programme."
  filtres:
    - cle: tous
      libelle: Tous
    - cle: um6p
      libelle: UM6P
    - cle: lycees
      libelle: Lycées Mohammed VI d'Excellence
    - cle: gef
      libelle: Grandes Écoles FR
    - cle: gem
      libelle: Grandes Écoles MA
  etablissements:
    - nom: Université Mohammed VI Polytechnique
      ville: Benguerir
      programme: um6p
    - nom: Lycée Mohammed VI d'Excellence (LM6E)
      ville: Benguerir
      programme: lycees
    - nom: LYDEX
      ville: Rabat
      programme: lycees
    - nom: Lycée d'Excellence de Laâyoune
      ville: Laâyoune
      programme: lycees
    - nom: École polytechnique
      ville: Palaiseau
      programme: gef
    - nom: CentraleSupélec
      ville: Gif-sur-Yvette
      programme: gef
    - nom: École nationale des ponts et chaussées
      ville: Champs-sur-Marne
      programme: gef
    - nom: IMT Atlantique
      ville: Brest, Nantes, Rennes
      programme: gef
    - nom: Centrale Nantes
      ville: Nantes
      programme: gef
    - nom: Grenoble INP - Ensimag
      ville: Grenoble
      programme: gef
    - nom: Mines Nancy
      ville: Nancy
      programme: gef
    - nom: École Mohammadia d'ingénieurs (EMI)
      ville: Rabat
      programme: gem
    - nom: École Hassania des travaux publics (EHTP)
      ville: Casablanca
      programme: gem
# Talents FIRSI : le bloc s'affiche automatiquement à partir de 6 portraits (voir « Brief FIRSI Talent »).
talents:
  minimum: 6
  titre:
    avant: Talents
    valeur: FIRSI
    apres: ""
  texte: "Prix, projets de recherche, initiatives entrepreneuriales : découvrez des boursiers qui font avancer leur domaine."
  lire: Lire son parcours
  fermer: Fermer
  q_parcours: Mon parcours
  q_projet: Mon projet
  q_bourse: Ce que la bourse FIRSI a changé
  # Modèle d'un portrait :
  # - nom: Prénom Nom
  #   photo: /assets/img/uploads/talents/prenom-nom.jpg
  #   etablissement: Établissement
  #   programme: Programme FIRSI
  #   realisation: Réalisation en une phrase
  #   citation: Citation courte, 20 mots maximum
  #   parcours: Trois ou quatre phrases
  #   projet: Trois ou quatre phrases
  #   bourse: Deux ou trois phrases
  portraits: []
renvois:
  - icone: fa-hands-helping
    titre: Notre accompagnement
    texte: "Ateliers, rencontres et préparation à la vie professionnelle : découvrez ce que la FIRSI propose à ses boursiers."
    bouton: Découvrir
    page: accompagnement
  - icone: fa-users
    titre: Le réseau alumni
    texte: "Et après ? Nos anciens boursiers forment un réseau présent au Maroc et à l'international."
    bouton: Explorer le réseau
    page: alumni
---
