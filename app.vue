<script setup lang="ts">
import {useFocus} from '@vueuse/core'
import {onMounted, onUnmounted, ref, useTemplateRef} from 'vue';
import {io} from "socket.io-client";
import {Peer} from "peerjs";
import {v4 as uuid} from "uuid";

const moFoHost = 'localhost';
const mainScreen = 'mainScreen';
const maID = uuid();

let peer = null;

const jc = () => {
  peer = new Peer({
    host: moFoHost,
    port: 3030,
    path: '/peerjs',
  });
}

const socket = io('ws://localhost:3030');

const nick = ref('');
let userInfo = {};
const password = ref('');
const msg = ref('');
const errorMsg = ref('');
const nickSetted = ref(false);
const videoChat = ref(false);
const videoOn = ref(true);
const microOn = ref(true)
const pms = ref([]);
const chUsers = ref([]);
const curChannel = ref(mainScreen);
let msgHistory = [];
let mesHisPoint = 0;
let token = '';

const inputMsg = useTemplateRef<HTMLInputElement>('inputMsg');
const { focused: inputMsgFocus } = useFocus(inputMsg, { initialValue: true })

const channels = ref([
  {
    "title": mainScreen,
    "users": [nick.value],
    "isPswd": false,
    "pass": '',
    "adminNick": ''
  }
]);

const initMsgs = [
  {channel: mainScreen, color: 'black', text: '/channels - display random channels (limit 100)', data: 0},
  {channel: mainScreen, color: 'black', text: '/channels add *title* *password* - create channel (*password* - optional)', data: 0},
  {channel: mainScreen, color: 'black', text: '/channels find *title*/*description* - search channels with *title* or *description*', data: 0},
  {channel: mainScreen, color: 'black', text: '/channel ban *nick* - ban *nick* on current channel', data: 0},
  {channel: mainScreen, color: 'black', text: '/channel unban *nick* - unban *nick* on current channel', data: 0},
  {channel: mainScreen, color: 'black', text: '/channel set description *description* - sets channel *description*, while on channel', data: 0},
  {channel: mainScreen, color: 'black', text: '/channel set password *password* - sets channel *password*, while on channel', data: 0},
  {channel: mainScreen, color: 'black', text: '/join *title* *password* - connect to channel *title* (*password* - if channel has password)', data: 0},
  {channel: mainScreen, color: 'black', text: '/private *nick* - start conversation with *nick*', data: 0},
  {channel: mainScreen, color: 'black', text: '/ignore *nick* - ignore *nick*', data: 0},
  {channel: mainScreen, color: 'black', text: '/unignore *nick* - remove from ignore *nick*', data: 0},
  //{channel: mainScreen, color: 'black', text: '/duel *nick* - duel with *nick*', data: 0},
  {channel: mainScreen, color: 'black', text: '/leave - disconnect channel', data: 0},
  {channel: mainScreen, color: 'black', text: '/quit - logout', data: 0},
];

const messages = ref(initMsgs);

onMounted(() => {
  // Access the DOM element after it's mounted

  //window.addEventListener("beforeunload", (event) => {
    //event.preventDefault();
    //socket.emit("disconnected");
  //});

  document.body.style.width = '99%';
  document.body.style.height = '100%';
  document.documentElement.style.width = '99%';
  document.documentElement.style.height = '100%';

  setTimeout(() => {
    let md = document.querySelector('div[data-v-app]');
    if (md) {
      md.style.width = '100%';
      md.style.height = '100%';
    }
  }, 200);
});

onUnmounted(() => {
  socket.emit("disconnected");
});

const setNick = () => {
  if (nick.value.trim().length) {
    setTimeout(() => {
      socket.emit("joinUser", nick.value.trim(), password.value);
    }, 500);
  } else {
    errorMsg.value = 'Nick should be!';
  }
}

socket.on("login", (ansa, tok, info) => {
  if (ansa === 'Ok') {
    nickSetted.value = true;
    token = tok;
    userInfo = info;
  } else {
    errorMsg.value = ansa;
  }
});

socket.on('user-disconnected', (nick) => {
  for (let i = 0; i < pms.value.length; i++) {
    if (pms.value[i]['nick'] === nick) {
      pms.value[i]['color'] = 'red';
    }
  }
  let indx = -1;
  for (let i = 0; i < chUsers.value.length; i++) {
    if (chUsers.value[i]['nick'] === nick) {
      indx = i;
    }
  }
  if (indx > -1) {
    chUsers.value = chUsers.value.slice(indx, 1);
  }
});

const addMsg = (msg, chnl = mainScreen, clr = 'black', data = 0) => {
  if (!data) {
    data = Math.floor(Date.now() / 1000);
  }

  const dateObject = new Date(data * 1000);
  const year = dateObject.getFullYear();
  const month = dateObject.getMonth() + 1; // Add 1 as months are 0-indexed
  const day = dateObject.getDate();
  const hours = dateObject.getHours();
  const minutes = dateObject.getMinutes();
  const seconds = dateObject.getSeconds();
  const formattedDate = `${year}-${month.toString().padStart(2, '0')}-${day.toString().padStart(2, '0')}`;
  const formattedTime = `${hours.toString().padStart(2, '0')}:${minutes.toString().padStart(2, '0')}:${seconds.toString().padStart(2, '0')}`;

  msg = '['+formattedDate+' '+formattedTime+'] ' + msg;

  messages.value.push({channel: chnl, color: clr, text: msg, data: data});
}

const getChannels = () => {
  socket.emit("getChannels");
}

socket.on("gotChannels", (doc) => {
  messages.value.push({channel: mainScreen, color: 'black', text: 'Channels:', data: 0});
  doc.forEach(el => {
    let pswd = '';
    if (el.isPswd) {
      pswd = '(needs pass)';
      //<>&#9919;</>
    }
    messages.value.push({channel: mainScreen, color: 'black', text: el.title + ' ' + pswd + ' users: ' + el.users.length + ' admin: ' + el.adminNick + ' description: ' + (el.description ?? '(none)'), data: 0});
  });
});

const addChannel = (title, pswd) => {
  socket.emit("addChannel", title, pswd, nick.value, token);
}

socket.on("addingChannel", (ansa, chnl) => {
  if (ansa !== 'Ok') {
    addMsg(ansa, mainScreen, 'red', 0);
  } else {
    addMsg('Channel added', mainScreen, 'green', 0);
    channels.value.push(chnl);
  }
});

const findChannels = (title) => {
  socket.emit("findChannels", title);
}

socket.on("foundChannels", (ansa, chnls) => {
  if (ansa === 'Ok') {
    addMsg('Channels:', mainScreen, 'black', 0);
    chnls.forEach(el => {
      let pswd = '';
      if (el.isPswd) {
        pswd = '(need pass)';
      }
      addMsg(el.title + ' ' + pswd + ' users: ' + el.users.length + ' admin: ' + el.adminNick + ' description: ' + el.description, mainScreen, 'black', 0);
    });
  } else {
    addMsg(ansa, mainScreen, 'red', 0);
  }
});

const joinChannel = (title, pswd) => {
  socket.emit("joinChannel", title, pswd, nick.value, token);
}

socket.on("joinedChannel", (ansa, chnl) => {
  if (ansa !== 'Ok') {
    addMsg(ansa, mainScreen, 'red', 0);
  } else {
    //addMsg('Channel added', mainScreen, 'green', 0);
    channels.value.push(chnl);
  }
});

const leaveChannel = (title) => {
  socket.emit("leaveChannel", title, nick.value, token);
}

socket.on("leavedChannel", (ansa) => {
  addMsg(ansa, curChannel.value, 'red', 0);
  return;
});

socket.on("userChannelDisconnected", (uzr, title) => {
  if (uzr !== nick.value) {
    for (let i = 0; i < channels.value.length; i++) {
      if (channels.value[i].title === title) {
        if (channels.value[i]['users'].indexOf(uzr) !== -1) {
          channels.value[i]['users'] = channels.value[i]['users'].slice(channels.value[i]['users'].indexOf(uzr), 1);
        }
      }
    }
  }

  addMsg(uzr + ' left this channel.', curChannel.value, 'red', 0);
});

socket.on("userChannelConnected", (uzr, title) => {
  for (let i = 0; i < channels.value.length; i++) {
    if (channels.value[i].title === title) {
      if (channels.value[i]['users'].indexOf(uzr) === -1) {
        channels.value[i]['users'].push(uzr);
      }
    }
  }
});

const setChannelDesc = (desc) => {
  socket.emit("setChannelDesc", curChannel.value, desc, nick.value, token);
}

socket.on("setChannelDescAnswer", (status, doc) => {
  if (status === 'Ok') {
    addMsg(doc, curChannel.value, 'green', 0);
  } else {
    addMsg(doc, curChannel.value, 'red', 0);
  }
});

const banChannelUser = (uzr) => {
  socket.emit("banChannelUser", curChannel.value, uzr, nick.value, token);
}

socket.on("banChannelUserAnswer", (status, uzr, ch) => {
  if (status === 'Ok') {
    addMsg(uzr + ' was banned!', ch, 'orange', 0);
    if (uzr === nick.value) {
      leaveChannel(ch);
    }
  } else {
    addMsg(status, curChannel.value, 'red', 0);
  }
});

const unbanChannelUser = (uzr) => {
  socket.emit("unbanChannelUser", curChannel.value, uzr, nick.value, token);
}

socket.on("unbanChannelUserAnswer", (status, uzr, ch) => {
  if (status === 'Ok') {
    addMsg(uzr + ' was unbanned!', ch, 'green', 0);
  } else {
    addMsg(status, curChannel.value, 'red', 0);
  }
});

const ignoreNick = (uzr) => {
  socket.emit("ignoreNick", uzr, nick.value, token);
  if (userInfo.ignoring.indexOf(uzr) !== -1) {
    userInfo.ignoring.push(uzr);
  }
}

const unignoreNick = (uzr) => {
  socket.emit("unignoreNick", uzr, nick.value, token);
  if (userInfo.ignoring.indexOf(uzr) !== -1) {
    userInfo.ignoring = uzr.ignoring.slice(uzr.ignoring.indexOf(uzr), 1);
  }
}


const sendMsg = () => {
  const mesaga = msg.value.trim();

  msgHistory.push({chnl: curChannel.value, msg: mesaga});
  mesHisPoint = 0;

  if (mesaga === '/quit') {
    location.reload();
    return;
  }

  if (mesaga.startsWith('/') && curChannel.value === mainScreen) {
    if (mesaga === '/channels') {
      getChannels();
    } else if (mesaga.startsWith('/channels add')) {
      const parts = mesaga.split(" ");

      if (parts.length < 3) {
        addMsg('Title, plz...', mainScreen, 'red', 0);
        return ;
      }

      const title = parts[2];
      const re = /([a-z0-9_\-.]+)/i;

      if (!title.match(re)) {
        addMsg('Title must be in symbols: a-z 0-9 _ - .', mainScreen, 'red', 0);
        return ;
      }

      if (title.length > 100) {
        addMsg('Title length must be < 101', mainScreen, 'red', 0);
        return ;
      }

      if (title === mainScreen) {
        addMsg('Xa-xa', mainScreen, 'red', 0);
        return ;
      }

      let pswd = '';
      if (parts.length > 3) {
        pswd = parts[3];
      }

      addChannel(title, pswd);
    } else if (mesaga.startsWith('/channels find')) {
      const parts = mesaga.split(" ");
      if (parts.length < 3) {
        addMsg('Title plz...', mainScreen, 'red', 0);
        return ;
      }

      const title = parts[2];

      findChannels(title);
    } else if (mesaga.startsWith('/join')) {
      const parts = mesaga.split(" ");

      if (parts.length < 2) {
        addMsg('Title plz...', mainScreen, 'red', 0);
        return ;
      }

      const title = parts[1];

      if (title === mainScreen) {
        addMsg('Xa-xa', mainScreen, 'red', 0);
        return ;
      }

      for (let i = 0; i < channels.value.length; i++) {
        if (channels[i]['title'] === title) {
          addMsg('U r already.', mainScreen, 'red', 0);
          return ;
        }
      }

      let pswd = '';
      if (parts.length > 3) {
        pswd = parts[3];
      }

      joinChannel(title, pswd);

    } else if (mesaga.startsWith('/private')) {
      const parts = mesaga.split(" ");
      if (parts.length < 2) {
        addMsg('Nick plz...', mainScreen, 'red', 0);
        return ;
      }
      const nick = parts[1];
      let isset = false;
      for (let i = 0; i < pms.value.length; i++) {
        if (pms.value[i]['nick'] === nick) {
          isset = true;
        }
      }

      if (!isset) {
        pms.value.push({nick: nick, msgs: 0});
      }

      switchPM(nick);
    } else {
      addMsg('Unknown command, yet...', mainScreen, 'red', 0);
    }
  } else if (mesaga.startsWith('/leave') && curChannel.value !== mainScreen) {
    if (!curChannel.value.startsWith('@')) {

      if (curChannel.value === mainScreen) {
        addMsg('Xa-xa... No.', mainScreen, 'red', 0);
        return;
      }

      if (channels.value.length > 1) {
        let indx = -1;
        for (let i = 0; i < channels.value.length; i++) {
          if (channels.value[i]['title'] === curChannel.value) {
            indx = i;
          }
        }
        channels.value = channels.value.splice(indx, 1);

        leaveChannel(curChannel.value);
        switchChannel(mainScreen);
      }
    } else {
      const curPrvt = curChannel.value.substring(1);
      let indx = pms.value.indexOf(curPrvt);

      if (indx >= 0) {
        pms.value = pms.value.slice(indx, 1);
      }

      switchChannel(mainScreen);
    }
  } else if (mesaga.startsWith('/call') && curChannel.value !== mainScreen) {
    call();
  } else if (mesaga.startsWith('/') && curChannel.value !== mainScreen && !curChannel.value.startsWith('@')) {

    if (mesaga.startsWith('/channel set description')) {
      const parts = mesaga.split(" ");

      if (parts.length < 4) {
        addMsg('Description plz...', curChannel.value, 'red', 0);
        return ;
      }

      let desc = parts[3];

      setChannelDesc(desc);
    } else if (mesaga.startsWith('/channel ban')) {

      const parts = mesaga.split(" ");

      if (parts.length < 3) {
        addMsg('Nick plz...', curChannel.value, 'red', 0);
        return ;
      }

      banChannelUser(parts[2]);
    } else if (mesaga.startsWith('/channel unban')) {

      const parts = mesaga.split(" ");

      if (parts.length < 3) {
        addMsg('Nick plz...', curChannel.value, 'red', 0);
        return ;
      }

      unbanChannelUser(parts[2]);
    }

  } else if (mesaga.startsWith('/ignore')) {

    const parts = mesaga.split(" ");
    if (parts.length < 2) {
      addMsg('Nick plz...', mainScreen, 'red', 0);
      return ;
    }

    ignoreNick(parts[1]);
    addMsg(parts[1] + ' now is in ignore', curChannel.value, 'green', 0);
  } else if (mesaga.startsWith('/unignore')) {

    const parts = mesaga.split(" ");
    if (parts.length < 2) {
      addMsg('Nick plz...', mainScreen, 'red', 0);
      return ;
    }

    unignoreNick(parts[1]);
    addMsg(parts[1] + ' now is not in ignore', curChannel.value, 'green', 0);
  } else {
    // if (curChannel.value.startsWith('@')) {
    //   addMsg(msg, curChannel.value, 'black', 0);
    // }
    sockMsg(msg);
  }

  msg.value = '';

  setTimeout(() => {
    inputMsgFocus = true;
  }, 50);
}

const sockMsg = (sms) => {
  socket.emit("sendMsg", curChannel.value, nick.value, token, sms);
}

socket.on("gotMsg", (chnl, sms, fromNick, data) => {
  const dateObject = new Date(data * 1000);
  const year = dateObject.getFullYear();
  const month = dateObject.getMonth() + 1; // Add 1 as months are 0-indexed
  const day = dateObject.getDate();
  const hours = dateObject.getHours();
  const minutes = dateObject.getMinutes();
  const seconds = dateObject.getSeconds();
  const formattedDate = `${year}-${month.toString().padStart(2, '0')}-${day.toString().padStart(2, '0')}`;
  const formattedTime = `${hours.toString().padStart(2, '0')}:${minutes.toString().padStart(2, '0')}:${seconds.toString().padStart(2, '0')}`;

  if ( chnl.startsWith('@') ) {
    let msgFrom = fromNick;

    if (userInfo.hasOwnProperty('ignoring') && userInfo.ignoring && userInfo.ignoring.indexOf(msgFrom) !== -1) {
      return;
    }

    let isset = false;

    for (let i = 0; i < pms.value.length; i++) {
      if (pms.value[i]['nick'] === msgFrom) {
        isset = true;

        if (curChannel.value !== ('@' + msgFrom)) {
          pms.value[i]['msgs']++;
        }
      }
    }

    if (!isset) {
      pms.value.push({nick: msgFrom, msgs: 1});
    }

    let text = '<div>['+formattedDate+' '+formattedTime+'] &lt;'+msgFrom+'&gt;: <span>'+sms+'</span></div>';
    addMsg(text, '@' + msgFrom, 'black', data);
  } else {
    if (userInfo.hasOwnProperty('ignoring') && userInfo.ignoring && userInfo.ignoring.indexOf(fromNick) !== -1) {
      return;
    }

    let text = '<div>['+formattedDate+' '+formattedTime+'] &lt;'+fromNick+'&gt;: <span>'+sms+'</span></div>';

    addMsg(text, chnl, 'black', data);
  }
});

function stringToFragment(str) {
  const range = document.createRange();
  return range.createContextualFragment(str);
}

const switchPM = (nick) => {
  for (let i = 0; i < pms.value.length; i++) {
    if (pms.value[i]['nick'] === nick) {
      pms.value[i]['msgs'] = 0;
    }
  }

  curChannel.value = '@' + nick;
}

const switchChannel = (chnl) => {
  if (chnl === mainScreen) {
    chUsers.value = [nick.value];
  } else {
    channels.value.forEach((el) => {
      if (el.title === chnl) {
        chUsers.value = el.users;
      }
    })
  }

  curChannel.value = chnl;
}

const getFromHis = () => {
  let msh = [];

  msgHistory.forEach(el => {
    if (el.chnl === curChannel.value) {
      msh.push(el.msg);
    }
  });

  msh = msh.reverse();
  const elem = mesHisPoint - 1;

  if (msh[elem]) {
    msg.value = msh[elem];
    return true;
  }

  return false;
}

const fromHistoryUp = () => {
  mesHisPoint++;
  if (!getFromHis()) {
    mesHisPoint--;
  }
}

const fromHistoryDown = () => {
  mesHisPoint--;
  if (!getFromHis()) {
    mesHisPoint++;
  }
}

const kpress = (e) => {
  if (e.key === 'Enter') {
    sendMsg();
  }
  if (e.key === 'ArrowUp') {
    fromHistoryUp()
  }
  if (e.key === 'ArrowDown') {
    fromHistoryDown()
  }
}

const kpress2 = (e) => {
  if (e.key === 'Enter') {
    setNick();
  }
}

let myVideoStream;
const myVideo = document.createElement("video");

peer.on("open", (nic) => {
  console.log('my id is' + nic);
  socket.emit("join-room", curChannel.value, nick.value);
});

const call = () => {
  jc();

  navigator.mediaDevices
    .getUserMedia({
      audio: true,
      video: true,
    })
    .then((stream) => {
      myVideoStream = stream;
      addVideoStream(myVideo, stream, nick.value);

      peer.on("call", (call) => {
        call.answer(stream);
        const video = document.createElement("video");
        call.on("stream", (userVideoStream) => {
          addVideoStream(video, userVideoStream, nick.value);
        });
      });

      socket.on("user-connected", (nic) => {
        connectNewUser(nic, stream);
      });
    });

  videoChat.value = true;
}

const connectNewUser = (nic, stream) => {
  console.log('I call someone' + nic);
  const call = peer.call(nic, stream);
  const video = document.createElement("video");
  call.on("stream", (userVideoStream) => {
    addVideoStream(video, userVideoStream, nic);
  });
};

const addVideoStream = (video, stream, nic) => {
  video.srcObject = stream;
  video.id = 'vid-' + nic;
  video.addEventListener("loadedmetadata", () => {
    video.play();
    document.getElementById("video-grid").append(video);
  });
};

const stopCall = () => {
  peer.destroy();

  const myVideoElement = document.querySelector("video");
  if (myVideoElement){
    myVideoElement.remove();
  }

  socket.emit("userLeftCall", nick.value, curChannel.value);
  videoChat.value = false;
}


socket.on("userLeftCall", (n) => {
  const myVideoElement = document.getElementById('vid-' + n);
  if (myVideoElement){
    myVideoElement.remove();
  }
});

const mute = (on) => {
  if (on) {
    myVideoStream.getAudioTracks()[0].enabled = true;
  } else {
    myVideoStream.getAudioTracks()[0].enabled = false;
  }
}

const stopVideo = (on) => {
  if (on) {
    myVideoStream.getVideoTracks()[0].enabled = true;
  } else {
    myVideoStream.getVideoTracks()[0].enabled = false;
  }
}

</script>

<template style="">
  <div v-if="!nickSetted" style="display: flex; justify-content: center; align-items: center; width: 100%; height: 100%;">
    <div class="bg" style="flex: 1; display: flex; flex-direction: column; gap: 4px;">
      <input v-model="nick" type="text" placeholder="Nick" autofocus @keydown="kpress2" />
      <input v-model="password" type="password" placeholder="Password" @keydown="kpress2" />
      <div style="color: red">{{ errorMsg }}</div>
      <button @click="setNick()">Enter</button>
    </div>
  </div>
  <div v-else-if="videoChat" style="flex: 1; display: flex; flex-direction: column;">
    <div class="videos_group">
      <div id="video-grid">

      </div>
    </div>
    <div class="options">
      <div class="options_left">
        <div id="stopVideo" class="options_button">
            <button v-if="videoOn" style="background-color: green" @click="stopVideo(true)">Video on</button>
            <button v-else style="background-color: red" @click="stopVideo(false)">Video off</button>
        </div>
        <div id="muteButton" class="options_button">
            <button v-if="microOn" style="background-color: green" @click="mute(true)">Micro on</button>
            <button v-else style="background-color: red" @click="mute(false)"> Micro off</button>
        </div>
        <div id="disconnect" class="options_button background_red">
            <button @click="stopCall()">&#9940;</button>
        </div>
      </div>
    </div>
  </div>
  <div v-else style="width: 100%; min-width: 100%; height: 100%; min-height: 100%; padding: 4px;">
    <div class="main">
      <div style="flex-direction: row; display: flex; height: 80%; width: 100%; min-height: 90%;">
        <div style="flex-direction: column; display: flex; width: 80%;">
          <div v-for="msg in messages">
            <div v-if="msg.channel === curChannel" v-html="msg.text"></div>
          </div>
        </div>
        <div style="flex-direction: column; display: flex; width: 20%; height: 100%;">
          <div style="height: 30%;">
            <h3 style="margin: 1px; padding: 1px;">PM:</h3>
            <div v-for="pm in pms">
                <div>{{pm}}</div>
            </div>
          </div>
          <div style="height: 30%;">
            <h3 style="margin: 1px; padding: 1px;">Users:</h3>
            <div v-for="chU in chUsers">
                <div>{{chU}}</div>
            </div>
          </div>
          <div style="height: 30%;">
            <h3 style="margin: 1px; padding: 1px;">Channels:</h3>
            <div v-for="ch in channels" style="flex-direction: row; display: flex; ">
                <div v-if="curChannel === ch.title">&#9745;</div>
                <div v-if="ch.isPswd">&#9919;</div>
                <div>{{ch.title}}</div>
            </div>
          </div>
        </div>
      </div>
      <div style="flex-direction: row; display: flex; height: 100px;  width: 100%; padding: 2px; justify-content: center; align-items: center; margin-bottom: 5px;">
          <input v-model="msg" ref="inputMsg" type="text" @keydown="kpress" style="width: 99%; margin: 5px; padding: 2px; height: 30px;" />
          <button @click="sendMsg()" style="width: 50px; height: 30px;">
              &#9166;
          </button>
      </div>
    </div>
  </div>
</template>

<style scoped>
:root {
    --main-darklg: #1d2635;
    --main-dark: #161d29;
    --primary-color: #00B8A9;
    --main-light: #eeeeee;
    font-family: "Poppins", sans-serif;
}

body {
    width: 100%;
    height: 100%;
    margin: 0;
    padding: 0;
}
.bg {
    width: 100%;
    height: 100%;
    display: flex;
    flex: 1;
    justify-content: center;
    align-items: center;
}
.main {
    width: 100%;
    height: 100%;
    min-width: 100%;
    min-height: 100%;
    margin: 0;
    padding: 0;
    display: flex;
    flex: 1;
    justify-content: flex-start;
    align-items: flex-start;
    flex-direction: column;
}

.main_left {
    flex: 1;
    display: flex;
    flex-direction: column;
}

.videos_group {
    flex-grow: 1;
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 1rem;
    background-color: var(--main-dark);
}

video {
    height: 300px;
    border-radius: 1rem;
    margin: 0.5rem;
    width: 400px;
    object-fit: cover;
    transform: rotateY(180deg);
    -webkit-transform: rotateY(180deg);
    -moz-transform: rotateY(180deg);
}

.options {
    padding: 1rem;
    display: flex;
    background-color: var(--main-darklg);
}

.options_left {
    display: flex;
}

.options_right {
    margin-left: auto;
}

.options_button {
    display: flex;
    justify-content: center;
    align-items: center;
    background-color: var(--primary-color);
    height: 50px;
    border-radius: 50px;
    color: var(--main-light);
    font-size: 1.2rem;
    width: 50px;
    margin: 0 0.5rem;
}

.background_red {
    background-color: #f6484a;
}

.main_right {
    display: flex;
    flex-direction: column;
    flex: 0.3;
    background-color: #242f41;
}

.main_chat_window {
    flex-grow: 1;
    overflow-y: scroll;
}

.main_chat_window::-webkit-scrollbar {
    display: none;
}

.main_message_container {
    padding: 1rem;
    display: flex;
    align-items: center;
    justify-content: center;
}

.main_message_container > input {
    height: 50px;
    flex: 1;
    font-size: 1rem;
    border-radius: 5px;
    padding-left: 20px;
    border: none;
}

.messages {
    display: flex;
    flex-direction: column;
    margin: 1.5rem;
}

.message {
    display: flex;
    flex-direction: column;
}

.message > b {
    color: #eeeeee;
    display: flex;
    align-items: center;
    text-transform: capitalize;
}

.message > b > i {
    margin-right: 0.7rem;
    font-size: 1.5rem;
}

.message > span {
    background-color: #eeeeee;
    margin: 1rem 0;
    padding: 1rem;
    border-radius: 5px;
}

#video-grid {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
}

#showChat {
    display: none;
}

.header_back {
    display: none;
    position: absolute;
    font-size: 1.3rem;
    top: 17px;
    left: 28px;
    color: #fff;
}

@media (max-width: 700px) {
    .main_right {
        display: none;
    }
    .main_left {
        width: 100%;
        flex: 1;
    }

    video {
        height: auto;
        width: 100%;
    }

    #showChat {
        display: flex;
    }
}
</style>
