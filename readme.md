# Banana + Peach = <3

Just simple countdown site to count till setup date and show emoji animations

## Build

```
docker build -t bananapeach:latest .
```

## Simple test run

```
docker run --rm -d -p 8000:80 bananapeach:latest 
```

Check access:

```
curl localhost:8000
```
