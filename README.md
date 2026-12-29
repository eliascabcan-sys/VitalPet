# VitalPet

Aplicativo web para una clínica veterinaria: mascotas, citas, historial clínico, seguimiento posconsulta, triaje, certificados, catálogo y ventas. Roles: dueño, veterinario y administrador.

**Stack:** React, TypeScript, Vite · Python, FastAPI, SQLAlchemy · PostgreSQL

## Backend
```bash
cd backend
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env   # completar valores; crear la BD en PostgreSQL
uvicorn main:app --reload
```

## Frontend
```bash
cd frontend
npm install
npm run dev
```
