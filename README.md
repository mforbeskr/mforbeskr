```mermaid
%%{init: {'flowchart': {'htmlLabels': false, 'nodeSpacing': 25, 'rankSpacing': 40}}}%%
flowchart LR
    A["Seen mforbeskr.github.io?"] -- No --> B["Warning: Infinite loop.\nAlso I can do a handstand.\nSo... have you"] --> A
    A -- Yes --> C[["Enter Portfolio →"]]
    C ~~~ D["            "]

    click C "https://mforbeskr.github.io" "Visit Magnus's Portfolio" _blank
    style C fill:#6366f1,stroke:#4f46e5,color:#fff
    style D fill:none,stroke:none
```

