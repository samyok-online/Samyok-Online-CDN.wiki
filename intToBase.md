# intToBase(ll n, ll b)
### Input
 - `ll n` the integer in base 10
 - `ll b` the base to convert to
### Output
 - A `string` in base `b`

### Function

    string intToBase(ll n, ll base){
        string characters= "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ";
        string answer;
        ll what_power = floor(log(n) / log(base));
        while(what_power>=0){
            ll power = pow(base, what_power);
            ll multiples = n/power;
            n = n % power;
            answer += characters[multiples];
            what_power--;
        }
        return answer;
    }