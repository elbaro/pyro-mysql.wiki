```
export PYTHONPERFSUPPORT=1
sudo sysctl  kernel.kptr_restrict=0
sudo sysctl  kernel.perf_event_paranoid=-1
sudo sysctl  kernel.kptr_restrict=1
```

```
just build
PYTHONPATH=. cargo bench --bench bench --no-default-features
PYTHONPATH=. cargo bench --bench bench_concurrency --no-default-features
PYTHONPATH=. cargo bench --bench bench_sqlalchemy --no-default-features
PYTHONPATH=. cargo bench --bench bench_sqlalchemy_async --no-default-features
```

Profiling

```
cargo build --profile=profiling --lib --no-default-features
mv target/profiling/libpyro_mysql.so pyro_mysql/pyro_mysql.abi3.so
cargo build --profile=profiling --bin microbench  --no-default-features
PYTHONPERFSUPPORT=1 PYTHONPATH=. samply record ./target/profiling/microbench
```


Callgrind

```
PYTHONPATH=. valgrind --tool=callgrind ./target/profiling/microbench 
```