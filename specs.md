# Sistema StreamHub

# 1. Supabase
- URL = 'https://zdriboihloujzdjgtbmq.supabase.co'
- ANON_KEY = 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6Inpkcmlib2lobG91anpkamd0Ym1xIiwicm9sZSI6ImFub24iLCJpYXQiOjE3Nzg1MDc0MDIsImV4cCI6MjA5NDA4MzQwMn0.GqD3hDxuytt9HSHfqF0S5PR0er01Hq9Z6VMZhU3InGc'

# 2. Database

# 2.1 streams
CREATE TABLE streams (
    id SERIAL,
    titulo TEXT DEFAULT '',
    foto TEXT DEFAULT '',
    categoria TEXT DEFAULT '',
    link_youtube TEXT DEFAULT '',
    link_prime TEXT DEFAULT '',
    link_crunchyroll TEXT DEFAULT '',
    link_netflix TEXT DEFAULT '',
    link_disney TEXT DEFAULT ''
) 

# 3. Tecnologias
- PostgreSQL
- Supabase
- HTML5
- Bootstrap
- JavaScript

# 4. Especificações do Sistema
- Ser responsivo para mobile e desktop
- Possuir tema dark e light
- As categorias são: Filme, Série, Anime
- Os cards devem ser quadrados formato 16:9
- Os resultados devem ser mostrados por forma alfabetica crescente
- Filtro por plataforma
- Filtro por Categoria
- Cada item pode estar disponviveis em uma plataforma ou mais, nesse caso aparece o icone de hyperlink da plataforma
- A foto pode ser um link ou um upload de uma foto

# 5. Restrições
- Toda exclusão deve ter um confirm antes
