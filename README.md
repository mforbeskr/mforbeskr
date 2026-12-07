   ```mermaid
flowchart TD
    Start(["👀 Visitor lands on mforbeskr's GitHub"]) --> Check{"Have you checked out<br/>my portfolio yet?"}
    
    Check -- "No" --> Why["🤔 Why not? There's cool stuff<br/>(Tackly, Jumpo & more)"]
    Why --> Ready{"Ready to enter?"}
    
    Ready -- "Not yet" --> Bribe["🤸‍♂️ I can do a handstand while<br/>eating Korean food if you click it"]
    Bribe --> Ready
    
    Ready -- "Fine, let's go" --> Site
    Check -- "Yes" --> Again["🔥 Good taste. Go look at it again."]
    Again --> Site

    Site[["🚀 CLICK HERE: mforbeskr.github.io 🚀"]]
    click Site "https://mforbeskr.github.io" "Visit Magnus's Portfolio" _blank

    style Site fill:#6366f1,stroke:#4f46e5,stroke-width:3px,color:#ffffff
    style Start fill:#1e293b,stroke:#334155,color:#ffffff
```
- Fun facts: I love Korean food and I can do a handstand!
