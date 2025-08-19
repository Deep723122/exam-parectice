import React, { useEffect, useMemo, useState } from "react";
import { motion } from "framer-motion";
import { Check, X, RotateCcw, Play, Pause, ChevronRight, ChevronLeft, BarChart2, Upload, Download } from "lucide-react";

// ---------- Utility: Shuffle ----------
function shuffleArray(arr) {
  const a = [...arr];
  for (let i = a.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [a[i], a[j]] = [a[j], a[i]];
  }
  return a;
}

// ---------- Question Bank (100 Qs) ----------
// Each question: { id, question, options: [A,B,C,D], answerIndex, explanation }
const QUESTION_BANK = [
  { id: 1, question: "SQL stands for:", options: ["Structured Query Language", "Sequential Query Language", "Standard Question Language", "Simple Query Language"], answerIndex: 0, explanation: "SQL = Structured Query Language." },
  { id: 2, question: "Which is NOT a category of SQL commands?", options: ["DDL", "DML", "DQL", "DHL"], answerIndex: 3, explanation: "DHL is a courier, not an SQL command category." },
  { id: 3, question: "CREATE TABLE belongs to:", options: ["DDL", "DML", "TCL", "DCL"], answerIndex: 0, explanation: "CREATE TABLE defines schema → DDL." },
  { id: 4, question: "Which clause filters rows before grouping?", options: ["WHERE", "HAVING", "ORDER BY", "DISTINCT"], answerIndex: 0, explanation: "WHERE filters rows; HAVING filters groups." },
  { id: 5, question: "Best type to store names:", options: ["INT", "DATE", "VARCHAR", "FLOAT"], answerIndex: 2, explanation: "Variable-length strings like names use VARCHAR." },
  { id: 6, question: "Default ORDER BY sort:", options: ["Ascending", "Descending", "Random", "None"], answerIndex: 0, explanation: "ORDER BY defaults to ASC unless DESC is specified." },
  { id: 7, question: "PRIMARY KEY means:", options: ["Duplicates allowed", "NULLs allowed", "Uniquely identifies rows", "Only for foreign references"], answerIndex: 2, explanation: "PK uniquely identifies each row and disallows NULLs." },
  { id: 8, question: "Remove all rows, keep structure:", options: ["DELETE", "DROP", "TRUNCATE", "REMOVE"], answerIndex: 2, explanation: "TRUNCATE is DDL; it clears data but keeps the table." },
  { id: 9, question: "Not an aggregate function:", options: ["COUNT()", "SUM()", "MIN()", "PRINT()"], answerIndex: 3, explanation: "PRINT isn't an ANSI SQL aggregate function." },
  { id: 10, question: "LIKE operator is for:", options: ["Exact match", "Pattern match", "Sorting", "Grouping"], answerIndex: 1, explanation: "LIKE supports wildcard pattern matching (% and _)." },
  { id: 11, question: "Which adds a new column to a table?", options: ["ALTER TABLE ... ADD", "UPDATE ... SET", "INSERT INTO", "CREATE VIEW"], answerIndex: 0, explanation: "ALTER TABLE ... ADD column defines new schema element." },
  { id: 12, question: "Foreign key purpose:", options: ["Speed up queries", "Ensure referential integrity", "Store large text", "Encrypt data"], answerIndex: 1, explanation: "FK enforces that child values reference existing parent keys." },
  { id: 13, question: "Unique constraint allows:", options: ["Unlimited duplicates", "One NULL at most (implementation-dependent)", "Only negative values", "Only strings"], answerIndex: 1, explanation: "UNIQUE disallows duplicates; NULL handling can vary by DBMS." },
  { id: 14, question: "Which is DCL?", options: ["GRANT", "UPDATE", "SELECT", "MERGE"], answerIndex: 0, explanation: "GRANT/REVOKE are Data Control Language." },
  { id: 15, question: "TCL includes:", options: ["COMMIT and ROLLBACK", "CREATE and DROP", "SELECT and WHERE", "GRANT and REVOKE"], answerIndex: 0, explanation: "Transaction Control Language manages transactions: COMMIT/ROLLBACK/SAVEPOINT." },
  { id: 16, question: "Which clause groups rows?", options: ["GROUP BY", "ORDER BY", "HAVING", "JOIN"], answerIndex: 0, explanation: "GROUP BY aggregates rows by one or more columns." },
  { id: 17, question: "Correct wildcard for any number of characters in LIKE:", options: ["_", "%", "*", "?"], answerIndex: 1, explanation: "% matches 0+ characters; _ matches exactly one." },
  { id: 18, question: "To sort by two columns:", options: ["ORDER BY col1 + col2", "ORDER BY col1, col2", "SORT BY col1 THEN col2", "GROUP BY col1, col2"], answerIndex: 1, explanation: "ORDER BY col1, col2 sorts by col1 then col2." },
  { id: 19, question: "Which removes a table permanently?", options: ["DELETE", "TRUNCATE", "DROP TABLE", "ALTER TABLE"], answerIndex: 2, explanation: "DROP TABLE removes schema and data." },
  { id: 20, question: "Default NULL behavior in PK:", options: ["Allowed", "One NULL allowed", "Not allowed", "Only if text"], answerIndex: 2, explanation: "PRIMARY KEY columns cannot be NULL." },
  { id: 21, question: "Choose SELECT all columns:", options: ["SELECT ALL FROM t;", "SELECT * FROM t;", "GET * IN t;", "FETCH ALL t;"], answerIndex: 1, explanation: "SELECT * FROM table; returns all columns." },
  { id: 22, question: "Which finds unique values?", options: ["UNIQUE", "DISTINCT", "EXCEPT", "ONLY"], answerIndex: 1, explanation: "DISTINCT removes duplicates in result set." },
  { id: 23, question: "AVG() ignores:", options: ["Zeros", "NULLs", "Negatives", "Decimals"], answerIndex: 1, explanation: "Aggregate functions ignore NULLs by default." },
  { id: 24, question: "Which is a valid comparison operator?", options: ["=~", "<>", ":=", "=="], answerIndex: 1, explanation: "<> (or !=) is standard not-equal in SQL." },
  { id: 25, question: "JOIN combining all rows where keys equal is:", options: ["CROSS JOIN", "INNER JOIN", "FULL OUTER JOIN", "SELF JOIN"], answerIndex: 1, explanation: "INNER JOIN returns matches present in both tables." },
  { id: 26, question: "Which returns unmatched rows from left table?", options: ["RIGHT JOIN", "LEFT JOIN", "INNER JOIN", "CROSS JOIN"], answerIndex: 1, explanation: "LEFT JOIN → all left rows + matching right rows." },
  { id: 27, question: "A CROSS JOIN produces:", options: ["Intersection", "Cartesian product", "Union", "Difference"], answerIndex: 1, explanation: "CROSS JOIN → Cartesian product of rows." },
  { id: 28, question: "Subquery in WHERE typically returns:", options: ["Table only", "Scalar or list", "Trigger", "View"], answerIndex: 1, explanation: "Subqueries can be scalar, row, or table expressions depending on use." },
  { id: 29, question: "Which creates a named stored query?", options: ["VIEW", "TRIGGER", "SEQUENCE", "INDEX"], answerIndex: 0, explanation: "A VIEW is a virtual table based on a query." },
  { id: 30, question: "INDEX main purpose:", options: ["Ensure integrity", "Speed up reads", "Compress data", "Encrypt data"], answerIndex: 1, explanation: "Indexes accelerate lookups at cost of extra write overhead and storage." },
  { id: 31, question: "NOT NULL constraint means:", options: ["Value must be unique", "Value cannot be empty string", "Value cannot be NULL", "Value must be positive"], answerIndex: 2, explanation: "NOT NULL disallows SQL NULL." },
  { id: 32, question: "Check constraint example:", options: ["CHECK (age >= 18)", "DEFAULT NOW()", "FOREIGN KEY(name)", "PRIMARY KEY(text)"], answerIndex: 0, explanation: "CHECK enforces a boolean condition per row." },
  { id: 33, question: "To rename a table:", options: ["RENAME TABLE old TO new", "ALTER TABLE old RENAME TO new", "CHANGE TABLE old new", "UPDATE TABLE NAME"], answerIndex: 1, explanation: "Standard form uses ALTER TABLE ... RENAME TO ... (vendor variants exist)." },
  { id: 34, question: "Which is a set operator?", options: ["UNION", "JOIN", "GROUP BY", "ORDER BY"], answerIndex: 0, explanation: "UNION/UNION ALL/INTERSECT/EXCEPT are set operators." },
  { id: 35, question: "UNION vs UNION ALL:", options: ["Both remove duplicates", "UNION keeps duplicates", "UNION removes duplicates", "Neither can combine"], answerIndex: 2, explanation: "UNION removes duplicates; UNION ALL keeps them." },
  { id: 36, question: "Which keyword limits returned rows?", options: ["ONLY", "LIMIT / FETCH", "TOP ONLY", "FIRST"], answerIndex: 1, explanation: "Standard uses FETCH FIRST n ROWS ONLY; many DBs use LIMIT/TOP." },
  { id: 37, question: "To change a column type:", options: ["ALTER TABLE ... MODIFY/ALTER COLUMN", "UPDATE TYPE", "SET TYPE", "CHANGE TYPE"], answerIndex: 0, explanation: "ALTER TABLE ... ALTER/MODIFY COLUMN is used." },
  { id: 38, question: "DELETE without WHERE does what?", options: ["Deletes one row", "Errors out", "Deletes all rows", "Drops table"], answerIndex: 2, explanation: "DELETE FROM table; removes all rows (caution!)." },
  { id: 39, question: "TRIGGER fires on:", options: ["Client login", "Data events like INSERT/UPDATE/DELETE", "Backup", "Shutdown"], answerIndex: 1, explanation: "Triggers run on data modification events per defined timing." },
  { id: 40, question: "DEFAULT constraint does:", options: ["Fills missing values", "Forces uniqueness", "Prevents NULLs", "Creates index"], answerIndex: 0, explanation: "DEFAULT supplies a value if none is provided." },
  { id: 41, question: "ACID – A stands for:", options: ["Availability", "Atomicity", "Authenticity", "Asymmetry"], answerIndex: 1, explanation: "ACID: Atomicity, Consistency, Isolation, Durability." },
  { id: 42, question: "Isolation in ACID means:", options: ["Encrypted data", "Concurrent transactions do not interfere", "Only one user allowed", "Read-only mode"], answerIndex: 1, explanation: "Each transaction appears to run alone." },
  { id: 43, question: "Durability ensures:", options: ["Faster queries", "Data persists after commit and crash", "Less disk usage", "No locks"], answerIndex: 1, explanation: "Once COMMIT happens, changes survive failures." },
  { id: 44, question: "Which starts a transaction (where supported)?", options: ["BEGIN/START TRANSACTION", "OPEN TRANSACTION", "CREATE TRANSACTION", "RUN TRANSACTION"], answerIndex: 0, explanation: "BEGIN / START TRANSACTION is common." },
  { id: 45, question: "ROLLBACK does:", options: ["Saves changes", "Undoes uncommitted changes", "Creates backup", "Ends session"], answerIndex: 1, explanation: "ROLLBACK reverts to last SAVEPOINT or start of transaction." },
  { id: 46, question: "SAVEPOINT purpose:", options: ["Name a partial commit", "Create a point to rollback to", "Lock a table", "Grant privilege"], answerIndex: 1, explanation: "SAVEPOINT marks a position for partial rollback." },
  { id: 47, question: "Which clause filters groups?",
    options: ["GROUP BY", "HAVING", "WHERE", "QUALIFY"], answerIndex: 1, explanation: "HAVING filters group results after grouping." },
  { id: 48, question: "COUNT(*) counts:", options: ["Only non-NULL", "All rows", "Only numeric", "Only unique"], answerIndex: 1, explanation: "COUNT(*) counts all rows including NULLs." },
  { id: 49, question: "COUNT(col) counts:", options: ["All rows", "Only non-NULL values in col", "Only unique", "Only zeros"], answerIndex: 1, explanation: "COUNT(col) ignores NULLs in that column." },
  { id: 50, question: "Which returns both matched and unmatched from both tables?", options: ["FULL OUTER JOIN", "INNER JOIN", "LEFT JOIN", "RIGHT JOIN"], answerIndex: 0, explanation: "FULL OUTER JOIN keeps all rows from both sides (if supported)." },
  { id: 51, question: "A candidate key is:", options: ["Any foreign key", "A minimal set of attributes that can be PK", "A non-unique column", "A composite of all columns"], answerIndex: 1, explanation: "Candidate keys are minimal unique identifiers; one becomes PK." },
  { id: 52, question: "Surrogate key example:", options: ["email", "SSN", "auto-increment integer id", "first_name + last_name"], answerIndex: 2, explanation: "A system-generated identifier is a surrogate key." },
  { id: 53, question: "Normalization goal:", options: ["Increase redundancy", "Eliminate anomalies", "Slow queries", "Remove indexes"], answerIndex: 1, explanation: "Normalization reduces redundancy and anomalies." },
  { id: 54, question: "1NF requires:", options: ["No partial dependency", "Atomic values (no repeating groups)", "No transitive dependency", "All FDs on keys"], answerIndex: 1, explanation: "1NF: atomic columns and no repeating groups." },
  { id: 55, question: "2NF fixes:", options: ["Repeating groups", "Partial dependency on part of composite key", "Transitive dependency", "All of these"], answerIndex: 1, explanation: "2NF removes partial dependencies." },
  { id: 56, question: "3NF removes:", options: ["Dependencies between non-key attributes", "Primary keys", "All joins", "Indexes"], answerIndex: 0, explanation: "3NF removes transitive dependencies (non-key → non-key)." },
  { id: 57, question: "Denormalization may be used to:", options: ["Speed reads with redundancy", "Reduce storage strictly", "Avoid backups", "Replace constraints"], answerIndex: 0, explanation: "Denormalization trades redundancy for performance." },
  { id: 58, question: "Which clause alias columns?",
    options: ["AS", "ALIAS", "LET", "WITH NAME"], answerIndex: 0, explanation: "SELECT col AS alias provides a column alias." },
  { id: 59, question: "BETWEEN is inclusive?",
    options: ["Yes, inclusive of endpoints", "No, exclusive", "Depends on DB", "Only for strings"], answerIndex: 0, explanation: "BETWEEN a AND b is inclusive of a and b." },
  { id: 60, question: "IN list best use:", options: ["Compare with set of constants/subquery list", "Math addition", "Change datatype", "Define index"], answerIndex: 0, explanation: "IN checks membership in a set/list." },
  { id: 61, question: "NOT IN with NULLs can:", options: ["Always true", "Be unknown and filter out rows", "Crash server", "Duplicate rows"], answerIndex: 1, explanation: "NULL in list causes three-valued logic; comparisons may be UNKNOWN." },
  { id: 62, question: "COALESCE does:", options: ["Concatenate strings", "Return first non-NULL argument", "Cast type", "Open cursor"], answerIndex: 1, explanation: "COALESCE(a,b,...) returns first non-NULL." },
  { id: 63, question: "CASE expression is used to:", options: ["Create table", "Do conditional logic in queries", "Grant privilege", "Start transaction"], answerIndex: 1, explanation: "CASE provides conditional expressions in SELECT/ORDER BY/etc." },
  { id: 64, question: "Which creates a copy of table structure only?", options: ["CREATE TABLE new AS SELECT * FROM old", "CREATE TABLE new LIKE old (vendor)", "INSERT INTO new SELECT * FROM old", "ALTER TABLE new COPY old"], answerIndex: 1, explanation: "CREATE TABLE ... LIKE ... (vendor-specific) or SELECT with false predicate; structure-only depends on DBMS." },
  { id: 65, question: "Which command removes a column?", options: ["ALTER TABLE ... DROP COLUMN", "DELETE COLUMN", "REMOVE COLUMN", "TRUNCATE COLUMN"], answerIndex: 0, explanation: "ALTER TABLE DROP COLUMN removes a column." },
  { id: 66, question: "A view stores:", options: ["Data physically always", "Only the query definition", "Only indexes", "Nothing usable"], answerIndex: 1, explanation: "A (standard) view stores the query; materialized views store data." },
  { id: 67, question: "Materialized view:", options: ["Virtual only", "Physically stores result set", "Same as index", "Same as trigger"], answerIndex: 1, explanation: "Materialized view caches query output for performance." },
  { id: 68, question: "Granting SELECT on table is:", options: ["TCL", "DCL", "DDL", "DML"], answerIndex: 1, explanation: "Privileges are managed by GRANT/REVOKE → DCL." },
  { id: 69, question: "Which statement inserts rows?", options: ["ADD INTO", "INSERT INTO", "PUT INTO", "APPEND"], answerIndex: 1, explanation: "INSERT INTO ... VALUES/SELECT ... adds rows." },
  { id: 70, question: "UPDATE without WHERE:", options: ["Updates one row", "Errors out", "Updates all rows", "Creates new table"], answerIndex: 2, explanation: "UPDATE table SET ...; affects every row." },
  { id: 71, question: "Constraint to auto-fill time: (typical)", options: ["DEFAULT CURRENT_TIMESTAMP", "CHECK time()", "NOT NULL time", "AUTO TIME"], answerIndex: 0, explanation: "DEFAULT CURRENT_TIMESTAMP fills when not provided (vendor-specific names)." },
  { id: 72, question: "Composite primary key means:", options: ["Two PKs on table", "PK made of multiple columns", "PK duplicated in child", "Temporary key"], answerIndex: 1, explanation: "A PK can be defined on multiple columns together." },
  { id: 73, question: "Which clause eliminates duplicates after aggregation groups?", options: ["DISTINCT within aggregate", "HAVING DISTINCT", "UNIQUE GROUP", "FILTER UNIQUE"], answerIndex: 0, explanation: "Some DBs support DISTINCT inside aggregates, e.g., COUNT(DISTINCT col)." },
  { id: 74, question: "To prevent delete of parent row with children:", options: ["ON DELETE CASCADE", "ON DELETE RESTRICT/NO ACTION", "ON UPDATE SET NULL", "CHECK PARENT"], answerIndex: 1, explanation: "RESTRICT/NO ACTION prevents deletion if child rows exist." },
  { id: 75, question: "ON DELETE CASCADE does:", options: ["Prevents deletion", "Deletes child rows automatically", "Updates child keys", "Ignores FK"], answerIndex: 1, explanation: "Cascade deletes dependent child rows when parent is deleted." },
  { id: 76, question: "Which returns maximum value?", options: ["COUNT", "SUM", "MAX", "TOP"], answerIndex: 2, explanation: "MAX() returns maximum of an expression." },
  { id: 77, question: "ORDER of SQL clauses in SELECT: (conceptual)", options: ["SELECT→FROM→WHERE→GROUP BY→HAVING→ORDER BY", "FROM→SELECT→WHERE→ORDER BY→GROUP BY", "WHERE→FROM→SELECT→HAVING→GROUP BY", "SELECT→WHERE→FROM→HAVING→ORDER BY"], answerIndex: 0, explanation: "Typical teaching order; actual logical processing order starts with FROM/WHERE." },
  { id: 78, question: "Which returns number of distinct rows per group?", options: ["COUNT(*)", "COUNT(DISTINCT col)", "SUM(DISTINCT col)", "MIN(col)"], answerIndex: 1, explanation: "COUNT(DISTINCT col) counts unique non-NULL values." },
  { id: 79, question: "Alias table in JOIN using:", options: ["AS t", "ALIAS t", "WITH t", "RENAME t"], answerIndex: 0, explanation: "FROM table AS t (AS optional in many DBs)." },
  { id: 80, question: "HAVING without GROUP BY applies to:", options: ["No rows", "Whole result as one group", "Only views", "Only subqueries"], answerIndex: 1, explanation: "HAVING works on implicit single group if no GROUP BY." },
  { id: 81, question: "EXISTS subquery returns true if:", options: ["Subquery returns any row", "All rows match", "Count > 10", "No NULLs"], answerIndex: 0, explanation: "EXISTS checks for presence of at least one row." },
  { id: 82, question: "Correlated subquery runs:", options: ["Once per query", "Once per outer row", "Only after commit", "Only in DDL"], answerIndex: 1, explanation: "It references outer query columns, executing per outer row." },
  { id: 83, question: "Window functions require:", options: ["OVER() clause", "HAVING", "GROUP BY", "TRIGGER"], answerIndex: 0, explanation: "Window functions operate with OVER(partition/order)." },
  { id: 84, question: "ROW_NUMBER() provides:", options: ["Unique row id per partition order", "Total rows", "Hash value", "Checksum"], answerIndex: 0, explanation: "ROW_NUMBER() assigns sequential numbers in window partitions." },
  { id: 85, question: "To get top 5 by salary (portable idea):", options: ["ORDER BY salary DESC FETCH FIRST 5 ROWS ONLY", "LIMIT 5 ORDER BY salary", "SELECT TOP 5 * ORDER BY salary", "GROUP BY salary LIMIT 5"], answerIndex: 0, explanation: "Standard SQL: FETCH FIRST n ROWS ONLY after ORDER BY." },
  { id: 86, question: "Which prevents dirty reads (typical)?", options: ["READ UNCOMMITTED", "READ COMMITTED", "NO ISOLATION", "AUTO"], answerIndex: 1, explanation: "READ COMMITTED blocks reading uncommitted rows (vendor specifics apply)." },
  { id: 87, question: "Which is not a transaction anomaly?", options: ["Dirty read", "Lost update", "Phantom read", "Left join"], answerIndex: 3, explanation: "Left join is a join type, not a concurrency anomaly." },
  { id: 88, question: "To remove duplicate rows from a table (keeping one):", options: ["Use DISTINCT in SELECT only", "Use ROW_NUMBER() in CTE to delete extras", "DROP TABLE", "TRUNCATE"], answerIndex: 1, explanation: "Common technique: delete rows where ROW_NUMBER()>1 per key." },
  { id: 89, question: "Which best defines a schema?", options: ["A single table", "A namespace of DB objects", "Only indexes", "Only data"], answerIndex: 1, explanation: "Schema groups tables, views, types, etc." },
  { id: 90, question: "Case-insensitive search portable approach:", options: ["LOWER(col) = LOWER(value)", "col == value", "LIKECI", "IGNORECASE"], answerIndex: 0, explanation: "Lower/upper both sides (may affect index use)." },
  { id: 91, question: "Which creates an auto-increment (generic idea):", options: ["SERIAL/IDENTITY/SEQUENCE", "TRIGGER ONLY", "PRIMARY KEY implies auto", "VIEW"], answerIndex: 0, explanation: "DBs use IDENTITY/SERIAL or SEQUENCE + default." },
  { id: 92, question: "To change owner/permissions you use:", options: ["DCL commands", "DML commands", "Aggregate functions", "Window functions"], answerIndex: 0, explanation: "GRANT/REVOKE/ALTER OWNER fall under DCL/DDL." },
  { id: 93, question: "SELECT DISTINCT with ORDER BY requires:", options: ["ORDER BY columns must be in SELECT list", "Any column allowed", "GROUP BY first", "HAVING mandatory"], answerIndex: 0, explanation: "Standard requires ORDER BY expressions appear in SELECT DISTINCT list." },
  { id: 94, question: "Numeric rounding function (typical):", options: ["ROUND()", "TRIM()", "SUBSTR()", "CONCAT()"], answerIndex: 0, explanation: "ROUND(n, d) rounds numbers (names may vary)." },
  { id: 95, question: "String remove spaces both ends:", options: ["TRIM()", "RTRIM() only", "LTRIM() only", "REPLACE()"], answerIndex: 0, explanation: "TRIM trims both sides; LTRIM/RTRIM are single-side." },
  { id: 96, question: "Date difference (generic):", options: ["DATEDIFF() is universal", "Use date arithmetic/INTERVAL functions", "Only subtract strings", "Not possible"], answerIndex: 1, explanation: "Approach depends on DB; intervals and arithmetic are used." },
  { id: 97, question: "To ensure emails contain @ (basic):", options: ["CHECK (email LIKE '%@%')", "DEFAULT '@'", "PRIMARY KEY(email)", "INDEX email"], answerIndex: 0, explanation: "A simple CHECK can enforce basic pattern (not full validation)." },
  { id: 98, question: "EXPLAIN/EXPLAIN PLAN shows:", options: ["User privileges", "Execution plan of a query", "Index definitions only", "Table data"], answerIndex: 1, explanation: "EXPLAIN reveals how DB intends to run the query." },
  { id: 99, question: "Which is safer for bulk delete/update:", options: ["Run without WHERE", "Use WHERE and test with SELECT first", "DROP TABLE first", "TRUNCATE always"], answerIndex: 1, explanation: "Validate the WHERE condition via SELECT before DML." },
  { id: 100, question: "Best practice for nullable foreign key:", options: ["Always NOT NULL", "Allow NULL if relationship optional", "Always cascade delete", "Never index"], answerIndex: 1, explanation: "If relationship is optional, FK can be NULL; index may still help." },
];

const KEY = "sql-quiz-progress-v1";

function usePersistentState(initial) {
  const [state, setState] = useState(() => {
    try {
      const raw = localStorage.getItem(KEY);
      return raw ? JSON.parse(raw) : initial;
    } catch {
      return initial;
    }
  });
  useEffect(() => {
    localStorage.setItem(KEY, JSON.stringify(state));
  }, [state]);
  return [state, setState];
}

export default function SQLQuizApp() {
  const [state, setState] = usePersistentState({
    started: false,
    shuffled: true,
    current: 0,
    answers: {}, // qid: { chosen, correct }
    score: 0,
    mode: "practice", // practice: immediate feedback; exam: feedback at end
    timeOn: false,
    seconds: 0,
    finished: false,
    order: [],
  });

  // Initialize order
  useEffect(() => {
    if (!state.started) return;
    if (state.order.length === 0) {
      const base = QUESTION_BANK.map((q, i) => i);
      const ord = state.shuffled ? shuffleArray(base) : base;
      setState((s) => ({ ...s, order: ord }));
    }
  }, [state.started]);

  // Timer
  useEffect(() => {
    if (!state.started || !state.timeOn || state.finished) return;
    const t = setInterval(() => {
      setState((s) => ({ ...s, seconds: s.seconds + 1 }));
    }, 1000);
    return () => clearInterval(t);
  }, [state.started, state.timeOn, state.finished]);

  const questions = useMemo(() => QUESTION_BANK, []);
  const total = questions.length;
  const idx = state.order[state.current] ?? 0;
  const q = questions[idx];
  const answered = state.answers[q?.id];

  function start(mode = "practice") {
    setState({
      started: true,
      shuffled: true,
      current: 0,
      answers: {},
      score: 0,
      mode,
      timeOn: true,
      seconds: 0,
      finished: false,
      order: [],
    });
  }

  function chooseOption(optIndex) {
    if (state.finished) return;
    if (!q) return;
    const correct = optIndex === q.answerIndex;
    const already = state.answers[q.id];
    if (already) return; // lock once answered

    const newAnswers = { ...state.answers, [q.id]: { chosen: optIndex, correct } };
    const newScore = state.score + (correct ? 1 : 0);
    setState((s) => ({ ...s, answers: newAnswers, score: newScore }));
  }

  function next() {
    if (state.current < total - 1) setState((s) => ({ ...s, current: s.current + 1 }));
  }
  function prev() {
    if (state.current > 0) setState((s) => ({ ...s, current: s.current - 1 }));
  }
  function finish() {
    setState((s) => ({ ...s, finished: true, timeOn: false }));
  }
  function resetAll() {
    localStorage.removeItem(KEY);
    setState({ started: false, shuffled: true, current: 0, answers: {}, score: 0, mode: "practice", timeOn: false, seconds: 0, finished: false, order: [] });
  }

  function exportProgress() {
    const blob = new Blob([JSON.stringify(state, null, 2)], { type: "application/json" });
    const url = URL.createObjectURL(blob);
    const a = document.createElement("a");
    a.href = url;
    a.download = `sql-quiz-progress.json`;
    a.click();
    URL.revokeObjectURL(url);
  }

  function importProgress(e) {
    const file = e.target.files?.[0];
    if (!file) return;
    const reader = new FileReader();
    reader.onload = () => {
      try {
        const data = JSON.parse(reader.result);
        setState(data);
      } catch (err) {
        alert("Invalid file");
      }
    };
    reader.readAsText(file);
  }

  const percent = Math.round((Object.keys(state.answers).length / total) * 100);

  return (
    <div className="min-h-screen w-full bg-gradient-to-br from-zinc-950 via-slate-900 to-zinc-900 text-white p-4 sm:p-8">
      <div className="max-w-5xl mx-auto">
        {/* Header */}
        <div className="flex items-center justify-between mb-6">
          <h1 className="text-2xl sm:text-3xl font-bold tracking-tight">SQL MCQ Mega Test (100 Qs)</h1>
          <div className="flex gap-2 items-center">
            <button onClick={resetAll} className="px-3 py-2 rounded-2xl bg-zinc-800 hover:bg-zinc-700 text-sm inline-flex items-center gap-2"><RotateCcw size={16}/> Reset</button>
            <button onClick={exportProgress} className="px-3 py-2 rounded-2xl bg-zinc-800 hover:bg-zinc-700 text-sm inline-flex items-center gap-2"><Download size={16}/> Export</button>
            <label className="px-3 py-2 rounded-2xl bg-zinc-800 hover:bg-zinc-700 text-sm inline-flex items-center gap-2 cursor-pointer">
              <Upload size={16}/> Import
              <input type="file" accept="application/json" className="hidden" onChange={importProgress}/>
            </label>
          </div>
        </div>

        {/* Start screen */}
        {!state.started && (
          <motion.div initial={{ opacity: 0, y: 16 }} animate={{ opacity: 1, y: 0 }} className="grid gap-4 sm:grid-cols-2">
            <div className="bg-zinc-900/60 rounded-2xl p-6 shadow-xl border border-zinc-800">
              <h2 className="text-xl font-semibold mb-2">Practice Mode</h2>
              <p className="text-sm text-zinc-300 mb-4">Instant feedback after each selection. Explanations are shown immediately—perfect for learning.</p>
              <button onClick={() => start("practice")} className="w-full py-3 rounded-2xl bg-emerald-600 hover:bg-emerald-500 font-semibold inline-flex gap-2 items-center justify-center"><Play size={18}/> Start Practice</button>
            </div>
            <div className="bg-zinc-900/60 rounded-2xl p-6 shadow-xl border border-zinc-800">
              <h2 className="text-xl font-semibold mb-2">Exam Mode</h2>
              <p className="text-sm text-zinc-300 mb-4">No explanations until the end. See your full report and corrections after finishing.</p>
              <button onClick={() => start("exam")} className="w-full py-3 rounded-2xl bg-indigo-600 hover:bg-indigo-500 font-semibold inline-flex gap-2 items-center justify-center"><Play size={18}/> Start Exam</button>
            </div>
          </motion.div>
        )}

        {/* Quiz Area */}
        {state.started && q && (
          <motion.div initial={{ opacity: 0 }} animate={{ opacity: 1 }} className="grid lg:grid-cols-[2fr_1fr] gap-6">
            <div className="bg-zinc-900/60 rounded-2xl p-6 shadow-xl border border-zinc-800">
              <div className="flex items-center justify-between mb-4">
                <div className="text-sm text-zinc-300">Question {state.current + 1} / {total}</div>
                <div className="text-sm text-zinc-300">Completed: {percent}%</div>
              </div>
              <h3 className="text-lg sm:text-xl font-semibold mb-4">{q.question}</h3>

              <div className="grid gap-3">
                {q.options.map((opt, i) => {
                  const chosen = answered?.chosen === i;
                  const isCorrect = q.answerIndex === i;
                  const locked = !!answered;
                  let style = "bg-zinc-800 hover:bg-zinc-700";
                  if (locked && chosen && isCorrect) style = "bg-emerald-700";
                  else if (locked && chosen && !isCorrect) style = "bg-rose-700";
                  else if (locked && isCorrect && state.mode === "exam") style = "bg-zinc-800"; // hide until end

                  return (
                    <button key={i} disabled={locked} onClick={() => chooseOption(i)} className={`text-left px-4 py-3 rounded-2xl border border-zinc-700 ${locked ? "cursor-not-allowed" : ""} ${style}`}>
                      <div className="flex items-center gap-2">
                        <span className="font-semibold">{String.fromCharCode(65 + i)}.</span>
                        <span>{opt}</span>
                      </div>
                    </button>
                  );
                })}
              </div>

              {/* Feedback */}
              {state.mode === "practice" && answered && (
                <div className={`mt-4 p-4 rounded-2xl border ${answered.correct ? "bg-emerald-900/30 border-emerald-700" : "bg-rose-900/30 border-rose-700"}`}>
                  <div className="flex items-center gap-2 font-semibold mb-1">
                    {answered.correct ? <Check size={18}/> : <X size={18}/>} 
                    <span>{answered.correct ? "Correct" : "Wrong"}</span>
                  </div>
                  {!answered.correct && (
                    <p className="text-sm text-zinc-200">Right answer: <span className="font-semibold">{q.options[q.answerIndex]}</span></p>
                  )}
                  <p className="text-sm text-zinc-300 mt-1">{q.explanation}</p>
                </div>
              )}

              <div className="flex items-center justify-between mt-6">
                <button onClick={prev} disabled={state.current===0} className="px-4 py-2 rounded-2xl bg-zinc-800 hover:bg-zinc-700 disabled:opacity-50 inline-flex items-center gap-2"><ChevronLeft size={16}/> Prev</button>
                <div className="text-sm text-zinc-300 flex items-center gap-3">
                  <button onClick={() => setState(s=>({ ...s, timeOn: !s.timeOn }))} className="px-3 py-2 rounded-2xl bg-zinc-800 hover:bg-zinc-700 inline-flex items-center gap-2">{state.timeOn ? <Pause size={16}/> : <Play size={16}/>} Timer</button>
                  <span>Time: {Math.floor(state.seconds/60)}m {state.seconds%60}s</span>
                </div>
                {state.current < total - 1 ? (
                  <button onClick={next} className="px-4 py-2 rounded-2xl bg-indigo-600 hover:bg-indigo-500 inline-flex items-center gap-2">Next <ChevronRight size={16}/></button>
                ) : (
                  <button onClick={finish} className="px-4 py-2 rounded-2xl bg-emerald-600 hover:bg-emerald-500 inline-flex items-center gap-2">Finish <Check size={16}/></button>
                )}
              </div>
            </div>

            {/* Sidebar */}
            <div className="space-y-6">
              <div className="bg-zinc-900/60 rounded-2xl p-5 shadow-xl border border-zinc-800">
                <div className="flex items-center justify-between mb-2">
                  <h4 className="font-semibold flex items-center gap-2"><BarChart2 size={18}/> Progress</h4>
                  <div className="text-sm text-zinc-300">Score: {state.score}/{total}</div>
                </div>
                <div className="grid grid-cols-10 gap-2">
                  {state.order.map((ordIdx, i) => {
                    const qq = questions[ordIdx];
                    const ans = state.answers[qq.id];
                    const base = "h-8 rounded-lg flex items-center justify-center text-xs";
                    const color = ans ? (ans.correct ? "bg-emerald-700" : "bg-rose-700") : (i===state.current ? "bg-indigo-700" : "bg-zinc-800");
                    return (
                      <button key={qq.id} onClick={() => setState(s=>({ ...s, current: i }))} className={`${base} ${color}`}>{i+1}</button>
                    );
                  })}
                </div>
              </div>

              <div className="bg-zinc-900/60 rounded-2xl p-5 shadow-xl border border-zinc-800">
                <h4 className="font-semibold mb-2">Settings</h4>
                <div className="space-y-2 text-sm">
                  <label className="flex items-center gap-2">
                    <input type="checkbox" className="accent-indigo-500" checked={state.shuffled} onChange={(e)=> setState(s=>({ ...s, shuffled: e.target.checked, order: [] }))}/>
                    Shuffle questions
                  </label>
                  <label className="flex items-center gap-2">
                    <input type="checkbox" className="accent-indigo-500" checked={state.mode === 'practice'} onChange={(e)=> setState(s=>({ ...s, mode: e.target.checked ? 'practice' : 'exam' }))}/>
                    Practice mode (instant feedback)
                  </label>
                </div>
              </div>

              {state.finished && (
                <div className="bg-emerald-900/20 border border-emerald-700 rounded-2xl p-5">
                  <h4 className="font-semibold mb-2">Exam Report</h4>
                  <p className="text-sm text-zinc-200 mb-3">You scored <span className="font-semibold">{state.score}</span> out of <span className="font-semibold">{total}</span> in {Math.floor(state.seconds/60)}m {state.seconds%60}s.</p>
                  <div className="text-sm text-zinc-300">Review your answers by clicking question numbers above. Correct answers and explanations are now visible.</div>
                </div>
              )}
            </div>
          </motion.div>
        )}

        {/* Footer */}
        <div className="mt-8 text-center text-xs text-zinc-400">Made for practice ✦ Progress auto-saves to your browser.</div>
      </div>
    </div>
  );
}
