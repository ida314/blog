---
title: "{{ replace .Name "-" " " | title }}"
description: "One line for search results and link previews"
date: {{ .Date | time.Format "2006-01-02" }}
tags: []
draft: true
---
