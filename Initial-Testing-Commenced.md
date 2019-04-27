Initial testing has been started with artillery and New Relic.  

## Right now with a config of: 
> config:
>  target: "http://localhost:3333"
>  phases:
>    - duration: 60
>      arrivalRate: 10
> http: 
>   pool: 10
> scenarios:
>     - flow:
>         - loop:
>             - get:
>                 url: "/1000"
>           count: 100


## Getting the below report: 
> Report @ 16:02:01(-0700) 2019-04-27
> Elapsed time: 20 seconds
>   Scenarios launched:  87
>   Scenarios completed: 2
>   Requests completed:  6007
>   RPS sent: 606.57
>   Request latency:
>     min: 4.7
>     max: 582.2
>     median: 107.5
>     p95: 174
>     p99: 298.3
>   Codes:
>     200: 2971
>     301: 3036


## New Relic Dashboard
https://drive.google.com/file/d/1yEqQSDVhwMYHU73iqMJ9CqQDvoZ6iLmf/view?usp=sharing

