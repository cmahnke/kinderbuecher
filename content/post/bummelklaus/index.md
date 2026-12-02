---
title: Kleines Volk
date: 2021-07-01T17:21:11+02:00
params:
  iiif:
    manifest: ./manifest.json
    structure:
      - label: {de: [Umschlag]}
        page: front
      - label: {de: [Bummelklaus]}
        page: page002
      - label: {de: [Der Prinz]}
        page: page004
      - label: {de: [Inge reißt aus]}
        page: page006
      - label: {de: [Wenn Kinder nicht brav zu Bett gehen]}
        page: page008
      - label: {de: ['Ute läßt''s schneien, mitten im Sommer']}
        page: page010
      - label: {de: [Die Geschichte vom ungeduldigen Rosinchen!]}
        page: page012
      - label: {de: [Michel und die Stelzen]}
        page: page014
      - label: {de: [Rückendeckel]}
        page: back
  iiifcontext: http://iiif.io/api/presentation/3/context.json
  year: 1955
description: '"Bummelklaus und andere Geschichten" von verschiedenen Autoren, erschienen ca. 1955 bei Scholz-Mainz, Wiesbaden. <a class="worldcat" href="http://www.worldcat.org/oclc/73285674">&nbsp;</a>'
outputs:
- html
- iiif-manifest
- mets
tags:
  - 1955
  - BRD
  - Deutsch
resources:
- src: "front.jpg"
  name: front
  params:
    iiif: front/info.json
    class: front
- src: "page001.jpg"
  name: title
  params:
    iiif: page001/info.json
    class: title
    hint: non-paged
- src: "page002.jpg"
  params:
    iiif: page002/info.json
    label: 2
- src: "page003.jpg"
  params:
    iiif: page003/info.json
    label: 3
- src: "page004.jpg"
  params:
    iiif: page004/info.json
    label: 4
- src: "page005.jpg"
  params:
    iiif: page005/info.json
    label: 5
- src: "page006.jpg"
  params:
    iiif: page006/info.json
    label: 6
- src: "page007.jpg"
  params:
    iiif: page007/info.json
    label: 7
- src: "page008.jpg"
  params:
    iiif: page008/info.json
    label: 8
- src: "page009.jpg"
  params:
    iiif: page009/info.json
    label: 9
- src: "page010.jpg"
  params:
    iiif: page010/info.json
    label: 10
- src: "page011.jpg"
  params:
    iiif: page011/info.json
    label: 11
- src: "page012.jpg"
  params:
    iiif: page012/info.json
    label: 12
- src: "page013.jpg"
  params:
    iiif: page013/info.json
    label: 13
- src: "page014.jpg"
  params:
    iiif: page014/info.json
    label: 14
- src: "page015.jpg"
  params:
    iiif: page015/info.json
    label: 15
- src: "page016.jpg"
  params:
    iiif: page016/info.json
- src: "page017.jpg"
  params:
    iiif: page017/info.json
- src: "back.jpg"
  name: back
  params:
    iiif: back/info.json
    class: back
---
Dieses Buch zeigt eindrucksvoll und mehr als einmal, warum Gänse grausame Tiere sind.
<!--more-->
Beachtenswert ist auch die Kopfbedeckung des Zauberers und die (entschärfte) Referenz auf den Daumenlutscher aus dem Struwwelpeter.

<div class="source">Gekauft im <a href="https://antiquariat-pretzsch.de/">Antiquariat Pretzsch N°2</a>.</div>
