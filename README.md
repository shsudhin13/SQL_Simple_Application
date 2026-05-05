#SQL_Simple_Application 
Built a frameworks and made a barebones version to show how the code works.

import pandas as pd
import sqlalchemy as db

engine = db.create_engine("postgresql://user:pass@localhost/db")

df = pd.read_sql("SELECT * FROM user_inputs", engine)

# ANALYSIS
df['input_length'] = df['input_text'].apply(len)

df.groupby('category')['numeric_value'].mean()

#basically turning this logic into a working SQL table structure.

 TABLE user_inputs{
    id integer
    PRIMARY KEY
    user_id INTEGER
    input_text TEXT
    category TEXT
    numeric_value REAL
    created_at TEXT
 }

 INSERT INTO user_inputs VALUES
(1, 101, 'Clicked signup button', 'engagement', 1, '2026-05-01'),
(2, 102, 'Viewed product page', 'engagement', 1, '2026-05-01'),
(3, 101, 'Purchased item', 'conversion', 59.99, '2026-05-02'),
(4, 103, 'Left review', 'feedback', 4, '2026-05-02'),
(5, 104, 'Clicked ad', 'engagement', 1, '2026-05-03'),
(6, 102, 'Purchased item', 'conversion', 120.50, '2026-05-03'),
(7, 105, 'Viewed product page', 'engagement', 1, '2026-05-04'),
(8, 101, 'Left review', 'feedback', 5, '2026-05-04'); #some data for testing

SELECT 
    SUM(numeric_value) AS total_revenue,
    AVG(numeric_value) AS avg_purchase
FROM user_inputs
WHERE category = 'conversion';

#look at real insights.


SELECT 
    user_id,
    SUM(
        CASE 
            WHEN category = 'engagement' THEN 1
            WHEN category = 'conversion' THEN 5
            WHEN category = 'feedback' THEN 2
            ELSE 0
        END
    ) AS engagement_score
FROM user_inputs
GROUP BY user_id
ORDER BY engagement_score DESC;



**NOTE: This is where I started. I had ai create the pipeline, went in and modified some identifiers before custom making some for a more generalized conceptual understanding.**
