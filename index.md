# Engineering

A collection of engineering knowledge, technical notes, and practical experiments.

这里记录技术概念、工程实践、问题排查，以及在真实项目中的经验总结。

## About

Engineering Notes is a personal technical knowledge base.

内容持续更新，重点关注原理理解、实践过程与可复用的工程经验。

---

# Recent quick notes
${widgets.commandButton("Create quick note", "Quick Note")}

${query[[
  from p = index.subPages("Inbox")
  order by p.lastModified desc
  limit 10 select templates.fullPageItem(p)
]]}

---

# Recent journal entries
${widgets.commandButton("Today's entry", "Journal: Today")}

${query[[
  from j = index.contentPages("journal")
  order by j.date desc
  limit 14
  select templates.pageItem(j)
]]}

---

# Recent incomplete tasks
${query[[
  from t = index.tasks()
  where not t.done
  order by t.pageLastModified
  desc limit 10
  select templates.taskItem(t)
]]}

---

# Recently modified pages
${query[[
  from p = index.contentPages()
  order by p.lastModified
  select {
    Name = markdown.link(p.name),
    Modified = p.lastModified
  }
]]}