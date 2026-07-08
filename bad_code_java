package com.company.userservice.service;
 
import java.util.List;
import java.util.Objects;
import java.util.Optional;
import java.util.logging.Logger;
 
public class UserService {
 
    private static final Logger LOGGER = Logger.getLogger(UserService.class.getName());
 
    private final UserRepository repository;
 
    public UserService(UserRepository repository) {
        this.repository = Objects.requireNonNull(repository);
    }
 
    public Optional<User> getUserById(long id) {
 
        if (id <= 0) {
            throw new IllegalArgumentException("Invalid user id");
        }
 
        return repository.findById(id);
    }
 
    public User registerUser(User user) {
 
        validateUser(user);
 
        LOGGER.info("Registering new user");
 
        return repository.save(user);
    }
 
    public List<User> getAllUsers() {
        return repository.findAll();
    }
 
    public void updateEmail(long id, String email) {
 
        if (email == null || email.isBlank()) {
            throw new IllegalArgumentException("Email cannot be empty");
        }
 
        User user = repository.findById(id)
                .orElseThrow(() -> new IllegalArgumentException("User not found"));
 
        user.setEmail(email.trim());
 
        repository.save(user);
    }
 
    private void validateUser(User user) {
 
        Objects.requireNonNull(user);
 
        if (user.getName() == null || user.getName().isBlank()) {
            throw new IllegalArgumentException("Invalid name");
        }
 
        if (user.getEmail() == null || user.getEmail().isBlank()) {
            throw new IllegalArgumentException("Invalid email");
        }
    }
}
