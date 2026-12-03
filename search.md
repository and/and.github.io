---
layout: default
title: Search
permalink: /search/
---

<h1 class="page-heading">Search</h1>

<form class="search-form" role="search" action="{{ "/search/" | relative_url }}" method="get">
  <label for="search-input" class="visually-hidden">Search posts</label>
  <input id="search-input" name="q" type="search" autocomplete="off" spellcheck="false" placeholder="Search posts, e.g. peanuts">
</form>
<p id="search-status" class="search-status" role="status" aria-live="polite"></p>
<ul id="search-results" class="post-list"></ul>
<noscript><p>Search needs JavaScript. The <a href="{{ "/archive/" | relative_url }}">archive</a> lists every post.</p></noscript>

<style>
.search-form{margin:8px 0 12px}
.search-form input{width:100%;max-width:var(--measure);font:inherit;font-size:1.25rem;color:var(--text);background:var(--surface);border:1px solid var(--rule);border-radius:8px;padding:10px 14px}
.search-form input:focus{outline:2px solid var(--accent);outline-offset:1px;border-color:var(--accent)}
.search-status{color:var(--muted);min-height:1.6em}
#search-results mark{background:var(--mark);color:inherit;border-radius:2px}
#search-results .post-excerpt{-webkit-line-clamp:3;line-clamp:3}
</style>

<script>
(function(){
  var input=document.getElementById('search-input'),status=document.getElementById('search-status'),list=document.getElementById('search-results');
  var posts=null,timer=null,topics={{ "/topics/" | relative_url | jsonify }};

  function esc(s){return s.replace(/[&<>"']/g,function(c){return{'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c];});}
  // Fold case and accents, so "creme" finds "crème".
  function fold(s){return s.normalize('NFD').replace(/[\u0300-\u036f]/g,'').toLowerCase();}
  function words(q){return fold(q).split(/\s+/).filter(Boolean);}
  // Mark each match, found on the folded text so "creme" also marks "crème".
  function hilite(text,ws){
    var f=fold(text);if(f.length!==text.length)f=text.toLowerCase();
    var on=new Array(text.length).fill(false);
    ws.forEach(function(w){for(var i=f.indexOf(w);i>=0;i=f.indexOf(w,i+w.length))for(var j=i;j<i+w.length;j++)on[j]=true;});
    var out='',open=false;
    for(var i=0;i<text.length;i++){
      if(on[i]!==open){out+=on[i]?'<mark>':'</mark>';open=on[i];}
      out+=esc(text[i]);
    }
    return out+(open?'</mark>':'');
  }
  // A short piece of the post around the first word that matched.
  function snippet(p,ws){
    var f=p.fx,i=-1;
    ws.some(function(w){i=f.indexOf(w);return i>=0;});
    if(i<0)return p.e;
    var a=Math.max(0,f.lastIndexOf(' ',Math.max(0,i-80))),b=f.indexOf(' ',i+160);if(b<0)b=f.length;
    return (a>0?'… ':'')+p.x.slice(a,b).trim()+(b<f.length?' …':'');
  }
  // Every word must appear somewhere. A title match counts most, then topics, then the summary, then the body.
  function score(p,ws){
    var s=0;
    for(var i=0;i<ws.length;i++){
      var w=ws[i],t=0;
      if(p.ft.indexOf(w)>=0)t+=10;
      if(p.fc.indexOf(w)>=0)t+=5;
      if(p.fe.indexOf(w)>=0)t+=3;
      if(p.fx.indexOf(w)>=0)t+=1;
      if(!t)return 0;
      s+=t;
    }
    return s;
  }
  function render(){
    var q=input.value.trim(),ws=words(q);
    var url=new URL(location.href);
    if(q)url.searchParams.set('q',q);else url.searchParams.delete('q');
    history.replaceState(null,'',url);
    list.innerHTML='';
    if(!ws.length){status.textContent=posts?posts.length+' posts to search.':'';return;}
    var hits=posts.map(function(p){return{p:p,s:score(p,ws)};}).filter(function(h){return h.s>0;})
      .sort(function(a,b){return b.s-a.s;});
    status.textContent=hits.length?(hits.length===1?'1 post':hits.length+' posts')+' found.':'No posts found for “'+q+'”.';
    list.innerHTML=hits.map(function(h){
      var p=h.p;
      return '<li class="post-row"><div class="post-meta">'+esc(p.d)+'</div><div class="post-main">'+
        '<a class="post-link" href="'+esc(p.u)+'"><h3 class="post-title">'+hilite(p.t,ws)+'</h3></a>'+
        '<p class="post-excerpt">'+hilite(snippet(p,ws),ws)+'</p>'+
        (p.c.length?'<div class="post-topics">'+p.c.map(function(c){return '<a href="'+esc(topics)+'#'+esc(c.toLowerCase().replace(/[^a-z0-9]+/g,'-'))+'">'+esc(c)+'</a>';}).join('')+'</div>':'')+
        '</div></li>';
    }).join('');
  }
  input.addEventListener('input',function(){clearTimeout(timer);timer=setTimeout(function(){if(posts)render();},120);});
  document.querySelector('.search-form').addEventListener('submit',function(e){e.preventDefault();if(posts)render();});

  input.value=new URLSearchParams(location.search).get('q')||'';
  input.focus();
  status.textContent='Loading posts…';
  fetch({{ "/search.json" | relative_url | jsonify }}).then(function(r){if(!r.ok)throw r.status;return r.json();}).then(function(data){
    posts=data.map(function(p){
      // Folding keeps every letter as one character for these posts, so positions in fx match positions in x.
      p.ft=fold(p.t);p.fc=fold(p.c.join(' '));p.fe=fold(p.e);p.fx=fold(p.x);
      if(p.fx.length!==p.x.length)p.fx=p.x.toLowerCase();
      return p;
    });
    render();
  }).catch(function(){status.textContent='Search could not load. The archive lists every post.';});
})();
</script>
