// Harmony Challenge - Multiplayer Team Sync Game (Next.js + Socket.IO)
// Full playable prototype with: rounds, question bank (Attributive Adjectives),
// auto-round progression, team limits, player avatars (initials), ready state,
// UI improvements, real A/B/C/D choices, game end ranking screen.
// Files are separated with comments like: === file: server.js ===

// === file: package.json ===
{
  "name": "harmony-challenge",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "dev": "node server.js & next dev",
    "start": "next start",
    "build": "next build"
  },
  "dependencies": {
    "next": "latest",
    "react": "latest",
    "react-dom": "latest",
    "socket.io": "^4.7.2",
    "socket.io-client": "^4.7.2",
    "cors": "^2.8.5",
    "nanoid": "^4.0.0"
  }
}

// === file: server.js ===
const { Server } = require('socket.io');
const http = require('http');
const express = require('express');
const cors = require('cors');
const { nanoid } = require('nanoid');

const app = express();
app.use(cors());
const server = http.createServer(app);
const io = new Server(server, { cors: { origin: '*' } });

// --- Question bank (Attributive Adjectives) ---
const QUESTIONS = [
  { prompt: "Describe a 'cat'", choices: ["a fluffy cat","a small cat","a playful cat","a black cat"] },
  { prompt: "Describe a 'bag'", choices: ["a leather bag","a large bag","a stylish bag","a cheap bag"] },
  { prompt: "Describe a 'house'", choices: ["a wooden house","a tall house","a cozy house","an old house"] },
  { prompt: "Describe a 'book'", choices: ["a long book","a colorful book","a boring book","a popular book"] },
  { prompt: "Describe a 'road'", choices: ["a narrow road","a quiet road","a busy road","a winding road"] },
  { prompt: "Describe a 'backpack'", choices: ["a heavy backpack","a waterproof backpack","a small backpack","a colorful backpack"] },
  { prompt: "Describe a 'teacher'", choices: ["a strict teacher","a friendly teacher","a busy teacher","a kind teacher"] },
  { prompt: "Describe a 'car'", choices: ["a fast car","a new car","a red car","a small car"] },
  { prompt: "Describe a 'restaurant'", choices: ["a famous restaurant","a cheap restaurant","a quiet restaurant","an elegant restaurant"] },
  { prompt: "Describe a 'movie'", choices: ["a funny movie","a long movie","a popular movie","a dramatic movie"] },
  { prompt: "Describe a 'student'", choices: ["a hardworking student","a quiet student","a talented student","a young student"] },
  { prompt: "Describe a 'hotel'", choices: ["a luxurious hotel","a small hotel","a modern hotel","a crowded hotel"] },
  { prompt: "Describe a 'suitcase'", choices: ["a heavy suitcase","a large suitcase","a durable suitcase","a cheap suitcase"] },
  { prompt: "Describe a 'tree'", choices: ["a tall tree","an old tree","a green tree","a beautiful tree"] },
  { prompt: "Describe a 'teacher\'s desk'", choices: ["a messy desk","a wooden desk","a large desk","a new desk"] }
];

// --- Room structure ---
// rooms = {
//  roomId: {
//    id, teams: { A: [players], B: [players] }, scores: {A:0,B:0},
//    roundIndex, roundsTotal, currentQuestion, playersReady: {socketId:true},
//    maxTeamSize
//  }
// }

const rooms = {};

function createRoom(roomId) {
  const roundsTotal = 6; // 5-6 rounds; we'll use 6
  const shuffled = QUESTIONS.sort(() => 0.5 - Math.random()).slice(0, roundsTotal);
  rooms[roomId] = {
    id: roomId,
    teams: { A: [], B: [] },
    scores: { A: 0, B: 0 },
    roundIndex: 0,
    roundsTotal,
    questions: shuffled,
    playersReady: {},
    maxTeamSize: 4,
    turnTeam: 'A',
    roundActive: false,
    choices: {}, // socketId -> choice
    finishedTeams: {}, // team -> true when submitted
  };
}

io.on('connection', (socket) => {
  console.log('connect', socket.id);

  socket.on('createRoom', ({ roomId }) => {
    const id = roomId || nanoid(6).toUpperCase();
    if (!rooms[id]) createRoom(id);
    socket.emit('roomCreated', { roomId: id });
  });

  socket.on('joinRoom', ({ roomId, team, name }) => {
    if (!rooms[roomId]) createRoom(roomId);
    const room = rooms[roomId];
    team = team === 'B' ? 'B' : 'A';

    // enforce team size
    if (room.teams[team].length >= room.maxTeamSize) {
      socket.emit('joinError', { message: `Team ${team} is full` });
      return;
    }

    const player = { id: socket.id, name: name || ('User-' + socket.id.slice(0,4)) };
    room.teams[team].push(player);
    socket.join(roomId);
    socket.data = { roomId, team, name: player.name };

    io.to(roomId).emit('roomUpdate', sanitizeRoom(room));
  });

  socket.on('setReady', ({ ready }) => {
    const { roomId } = socket.data || {};
    if (!roomId) return;
    const room = rooms[roomId];
    room.playersReady[socket.id] = !!ready;
    io.to(roomId).emit('roomUpdate', sanitizeRoom(room));

    // If all players in both teams are ready and round not active, start round
    const allPlayers = [...room.teams.A, ...room.teams.B].map(p => p.id);
    const allReady = allPlayers.length > 0 && allPlayers.every(id => room.playersReady[id]);
    if (allReady && !room.roundActive) startRound(roomId);
  });

  socket.on('submitChoice', ({ choice }) => {
    const { roomId, team } = socket.data || {};
    if (!roomId) return;
    const room = rooms[roomId];
    if (!room.roundActive) return;

    room.choices[socket.id] = choice;

    // Check if all players of the current turn team have chosen
    const turnTeam = room.turnTeam;
    const teamPlayers = room.teams[turnTeam];
    const allChosen = teamPlayers.length > 0 && teamPlayers.every(p => room.choices[p.id] !== undefined);

    if (allChosen) {
      // evaluate
      const choices = teamPlayers.map(p => room.choices[p.id]);
      const allMatch = choices.every(c => c === choices[0]);
      if (allMatch) room.scores[turnTeam] += 1;

      // mark finished
      room.finishedTeams[turnTeam] = { allMatch, choices };
      room.roundActive = false;

      io.to(roomId).emit('roundResult', {
        team: turnTeam,
        allMatch,
        choices,
        scores: room.scores,
        roundIndex: room.roundIndex
      });

      // clear choices for those players
      teamPlayers.forEach(p => { delete room.choices[p.id]; });

      // after short delay, move to next turn or next round
      setTimeout(() => proceedAfterTurn(roomId), 2000);
    }
  });

  socket.on('disconnect', () => {
    const { roomId } = socket.data || {};
    if (roomId && rooms[roomId]) {
      const room = rooms[roomId];
      ['A','B'].forEach(team => {
        room.teams[team] = room.teams[team].filter(p => p.id !== socket.id);
      });
      delete room.playersReady[socket.id];
      delete room.choices[socket.id];
      io.to(roomId).emit('roomUpdate', sanitizeRoom(room));
    }
  });
});

function startRound(roomId) {
  const room = rooms[roomId];
  if (!room) return;
  if (room.roundIndex >= room.roundsTotal) return;

  room.roundActive = true;
  room.finishedTeams = {};

  // current turnTeam already set; prompt question
  const q = room.questions[room.roundIndex];
  io.to(roomId).emit('roundStart', {
    roundIndex: room.roundIndex + 1,
    roundsTotal: room.roundsTotal,
    question: q,
    turnTeam: room.turnTeam
  });
}

function proceedAfterTurn(roomId) {
  const room = rooms[roomId];
  if (!room) return;

  // switch turn team; if both teams have finished this round, advance round
  if (!room.finishedTeams.A) room.turnTeam = 'A';
  else if (!room.finishedTeams.B) room.turnTeam = 'B';
  else {
    // both finished => next round
    room.roundIndex += 1;
    if (room.roundIndex >= room.roundsTotal) {
      // game over
      io.to(roomId).emit('gameEnd', { scores: room.scores });
      return;
    }
    // next round: alternate starting team
    room.turnTeam = room.roundIndex % 2 === 0 ? 'A' : 'B';

    // auto-start next round if everyone ready
    room.roundActive = false;
    // require ready to start next round
    io.to(roomId).emit('roomUpdate', sanitizeRoom(room));
    return;
  }

  // start next turn in same round
  startRound(roomId);
}

function sanitizeRoom(room) {
  return {
    id: room.id,
    teams: {
      A: room.teams.A.map(p => ({ id: p.id, name: p.name })),
      B: room.teams.B.map(p => ({ id: p.id, name: p.name }))
    },
    scores: room.scores,
    roundIndex: room.roundIndex,
    roundsTotal: room.roundsTotal,
    turnTeam: room.turnTeam,
    playersReady: Object.keys(room.playersReady).length
  };
}

const PORT = process.env.PORT || 4000;
server.listen(PORT, () => console.log('Server running on', PORT));

// === file: app/page.tsx ===
"use client";
import React, { useEffect, useState } from 'react';
import io from 'socket.io-client';

const socket = io(typeof window !== 'undefined' ? window.location.origin.replace(/^http/, 'ws') : 'http://localhost:4000');

function initials(name){ return name.split(' ').map(s=>s[0]?.toUpperCase()).slice(0,2).join(''); }

export default function Home(){
  const [roomId, setRoomId] = useState('');
  const [name, setName] = useState('');
  const [team, setTeam] = useState('A');
  const [room, setRoom] = useState(null);
  const [question, setQuestion] = useState(null);
  const [roundMeta, setRoundMeta] = useState(null);
  const [selected, setSelected] = useState(null);
  const [ready, setReady] = useState(false);
  const [messages, setMessages] = useState([]);
  const [gameEnded, setGameEnded] = useState(null);

  useEffect(()=>{
    socket.on('roomCreated', (d)=>{ setRoomId(d.roomId); addMsg('Room created: '+d.roomId); });
    socket.on('roomUpdate', (r)=>{ setRoom(r); });
    socket.on('roundStart', (meta)=>{ setQuestion(meta.question); setRoundMeta(meta); setSelected(null); addMsg(`Round ${meta.roundIndex} start — team ${meta.turnTeam}`); });
    socket.on('roundResult', (res)=>{ addMsg(`Team ${res.team} ${res.allMatch? 'matched! +1' : 'did not match.'}`); setRoom(prev=> ({...prev, scores: res.scores})); });
    socket.on('gameEnd', (d)=>{ setGameEnded(d); addMsg('Game ended'); });
    socket.on('joinError', (e)=>{ alert(e.message); });

    return ()=>{ socket.off(); };
  },[]);

  function addMsg(t){ setMessages(m=>[t,...m].slice(0,10)); }

  const createRoom = ()=>{ socket.emit('createRoom', {}); };
  const joinRoom = ()=>{
    if(!roomId || !name) return alert('enter room id & name');
    socket.emit('joinRoom', { roomId, team, name });
  };

  const toggleReady = ()=>{
    socket.emit('setReady', { ready: !ready });
    setReady(r=>!r);
  };

  const submitChoice = (choice)=>{
    setSelected(choice);
    socket.emit('submitChoice', { choice });
  };

  return (
    <div style={{fontFamily:'system-ui,Segoe UI',padding:20,maxWidth:1000,margin:'0 auto'}}>
      <h1 style={{fontSize:28}}>Harmony Challenge</h1>
      <p>Team-based attributive adjective game — sync choices with teammates.</p>

      <div style={{display:'flex',gap:20,marginTop:20}}>
        <div style={{flex:1,border:'1px solid #eee',padding:12,borderRadius:8}}>
          <h3>Lobby</h3>
          <div style={{display:'flex',gap:8,flexWrap:'wrap'}}>
            <input placeholder='Room ID' value={roomId} onChange={e=>setRoomId(e.target.value)} />
            <input placeholder='Your name' value={name} onChange={e=>setName(e.target.value)} />
            <select value={team} onChange={e=>setTeam(e.target.value)}>
              <option value='A'>Team A</option>
              <option value='B'>Team B</option>
            </select>
            <button onClick={createRoom}>Create</button>
            <button onClick={joinRoom}>Join</button>
          </div>

          {room && (
            <div style={{marginTop:12}}>
              <div>Room: {room.id}</div>
              <div style={{display:'flex',gap:12,marginTop:8}}>
                <div style={{flex:1}}>
                  <h4>Team A ({room.teams.A.length})</h4>
                  {room.teams.A.map(p=> (
                    <div key={p.id} style={{display:'flex',alignItems:'center',gap:8}}>
                      <div style={{width:36,height:36,display:'flex',alignItems:'center',justifyContent:'center',borderRadius:8,background:'#ddd'}}>{initials(p.name)}</div>
                      <div>{p.name}</div>
                    </div>
                  ))}
                </div>
                <div style={{flex:1}}>
                  <h4>Team B ({room.teams.B.length})</h4>
                  {room.teams.B.map(p=> (
                    <div key={p.id} style={{display:'flex',alignItems:'center',gap:8}}>
                      <div style={{width:36,height:36,display:'flex',alignItems:'center',justifyContent:'center',borderRadius:8,background:'#ddd'}}>{initials(p.name)}</div>
                      <div>{p.name}</div>
                    </div>
                  ))}
                </div>
              </div>

              <div style={{marginTop:10}}>
                <div>Scores: A {room.scores.A} — B {room.scores.B}</div>
                <div>Round: {room.roundIndex+1} / {room.roundsTotal}</div>
                <div>Turn: Team {room.turnTeam}</div>
                <div>Players ready: {room.playersReady}</div>
                <button onClick={toggleReady} style={{marginTop:8}}>{ready? 'Unready' : 'Ready'}</button>
              </div>
            </div>
          )}
        </div>

        <div style={{flex:2,border:'1px solid #eee',padding:12,borderRadius:8}}>
          <h3>Game</h3>

          {!question && (
            <div style={{padding:12}}>Waiting for round to start. All players in both teams must press Ready to begin the round.</div>
          )}

          {question && (
            <div>
              <div style={{fontWeight:700}}>Round {roundMeta.roundIndex} / {roundMeta.roundsTotal} — Turn: Team {roundMeta.turnTeam}</div>
              <div style={{marginTop:8,padding:12,border:'1px solid #ddd',borderRadius:6}}>
                <div style={{fontSize:18,fontWeight:600}}>{question.prompt}</div>
                <div style={{display:'grid',gridTemplateColumns:'1fr 1fr',gap:8,marginTop:12}}>
                  {question.choices.map((c,idx)=> (
                    <button key={idx} onClick={()=>submitChoice(c)} style={{padding:12,borderRadius:6,border:selected===c?'2px solid #333':'1px solid #ccc',background:selected===c?'#eef':''}}>{String.fromCharCode(65+idx)}. {c}</button>
                  ))}
                </div>
                <div style={{marginTop:8}}>You selected: {selected || '-'}</div>
                <div style={{marginTop:8,color:'#666'}}>Note: Only players on <strong>{roundMeta.turnTeam}</strong> make choices this turn.</div>
              </div>
            </div>
          )}

          {gameEnded && (
            <div style={{marginTop:12,padding:12,border:'2px solid #222',borderRadius:8}}>
              <h3>Game Over</h3>
              <div>Final Scores: A {gameEnded.scores.A} — B {gameEnded.scores.B}</div>
              <h4>Ranking</h4>
              <ol>
                {Object.entries(gameEnded.scores).sort((a,b)=>b[1]-a[1]).map(([team,score])=> (
                  <li key={team}>Team {team}: {score} pts</li>
                ))}
              </ol>
            </div>
          )}

        </div>
      </div>

      <div style={{marginTop:18}}>
        <h4>Activity</h4>
        <div style={{background:'#fafafa',padding:8,borderRadius:6}}>
          {messages.map((m,i)=>(<div key={i}>{m}</div>))}
        </div>
      </div>

      <div style={{marginTop:18,fontSize:12,color:'#777'}}>
        <div>Notes: max 4 players per team. Game uses 6 rounds. After both teams finish a round, advance to the next. Each perfect-match on a team's turn = +1 point.</div>
      </div>
    </div>
  );
}

// === End of project ===

