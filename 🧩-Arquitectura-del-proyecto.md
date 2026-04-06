## Fase de Desarrollo e Integración

```mermaid
graph TD
    User((👨‍🏫 Profesor/Alumno)) -->|1. Git Push| Repo[Repositorio en GitHub]
    
    subgraph Servidores de Netlify
        Repo -->|2. Notificación Automática| Build{⚡ Motor de Construcción}
        Build -->|3. Compilación| StaticFiles[📄 Archivos Listos <br/> HTML/CSS/JS]
    end

    style User fill:#e1f5fe,stroke:#01579b
    style Repo fill:#24292e,color:#fff
    style Build fill:#00ad9f,color:#fff
    style StaticFiles fill:#fff,stroke:#333,stroke-dasharray: 5 5
```

## Fase de Despliegue y Acceso

```mermaid
graph TD
    StaticFiles[📄 Archivos Listos] -->|4. Publicación| CDN((🌐 Red Global de Servidores))
    
    subgraph Dispositivos de Alumnos
        CDN -->|5. Petición HTTPS| Browser[💻 Navegador Web]
        Browser --> Student((📱 Visitante))
    end

    style StaticFiles fill:#fff,stroke:#333,stroke-dasharray: 5 5
    style CDN fill:#00ad9f,color:#fff
    style Student fill:#f9f,stroke:#333
```