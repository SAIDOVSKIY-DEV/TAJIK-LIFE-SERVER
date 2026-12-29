const express = require("express");
const http = require("http");
const { Server } = require("socket.io");

const app = express();
const server = http.createServer(app);
const io = new Server(server, { cors: { origin: "*" } });

const players = {};
const accounts = {};

app.get("/", (req, res) => res.send("TAJIK LIFE SERVER OK"));

io.on("connection", (socket) => {
  console.log("Player:", socket.id);

  socket.on("login", (name) => {
    if (!accounts[name]) accounts[name] = { money: 1000, car: "Nexia" };
    players[socket.id] = { name, x: 0, y: 0, z: 0 };
    socket.emit("account", accounts[name]);
    io.emit("players", players);
  });

  socket.on("move", (pos) => {
    if (players[socket.id]) {
      Object.assign(players[socket.id], pos);
      socket.broadcast.emit("players", players);
    }
  });

  socket.on("disconnect", () => {
    delete players[socket.id];
    io.emit("players", players);
  });
});

server.listen(process.env.PORT || 3000, () =>
  console.log("TAJIK LIFE SERVER START")
);
