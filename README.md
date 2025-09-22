# etl.py
import psycopg2

DB_PARAMS = {
    "dbname": "etl_db",
    "user": "postgres",
    "password": "password",
    "host": "localhost",
    "port": 5432
}

def run_etl():
    conn = psycopg2.connect(**DB_PARAMS)
    cur = conn.cursor()

    # Extract (simulate raw data insert)
    cur.execute("INSERT INTO staging_raw(name, age) VALUES ('Alice', 25), ('Bob', 30);")

    # Transform
    cur.execute("""
        INSERT INTO clean_users(name, age)
        SELECT name, age
        FROM staging_raw
        WHERE age >= 18;
    """)

    # Load
    cur.execute("TRUNCATE staging_raw;")
    conn.commit()
    print("ETL pipeline executed successfully.")
    cur.close()
    conn.close()

if __name__ == "__main__":
    run_etl()
-- schema.sql
CREATE TABLE staging_raw (
    id SERIAL PRIMARY KEY,
    name TEXT,
    age INT
);

CREATE TABLE clean_users (
    id SERIAL PRIMARY KEY,
    name TEXT,
    age INT
);
