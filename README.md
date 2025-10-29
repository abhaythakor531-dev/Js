# Js
import express from "express"; const app = express();  app.get("/", (req, res) => {   res.json({ message: "Hello from Abhay's Free API 🚀" }); });  app.listen(10000, () => console.log("Server running"));
