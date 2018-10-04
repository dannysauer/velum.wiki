Testing:

```
docker exec -it $(docker ps -q --filter name=velum-dashboard) bundle exec rubocop

docker exec -it $(docker ps -q --filter name=velum-dashboard) entrypoint.sh bash -c "RAILS_ENV=test bundle exec rspec"
```