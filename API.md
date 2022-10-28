  template<typename Fn, typename... Args, std::enable_if_t<!std::is_bind_expression_v<Fn>,int> = 0>
   fiber(Fn&& func, Args&&... args)
      : fiber({}, std::bind(std::forward<Fn>(func), std::forward<Args>(args)...));

   template<typename Fn, typename... Args, std::enable_if_t<!std::is_bind_expression_v<Fn>,int> = 0>
   fiber(fiber_params&& params, Fn&& func, Args&&... args)
      : fiber(std::move(params), std::bind(std::forward<Fn>(func), std::forward<Args>(args)...));

   template<typename Fn>
   fiber(Fn&& func) : fiber({}, std::forward<Fn>(func));

   template<typename Fn>
   fiber(fiber_params&& params, Fn&& func);


   fiber(const fiber&) = delete;
   fiber& operator=(const fiber&) = delete;

   ~fiber()

   fiber(fiber_base_ptr from) noexcept 
   fiber(fiber&& other) noexcept;
   fiber& operator=(fiber&& other) noexcept;
    fiber& set_joinonexit(bool set=true) noexcept;
    fiber& set_params(const char *nm, int lo=99, bool jn=false) noexcept;
   fiber& set_params(const std::string& nm, int lo=99, bool jn=false) noexcept;
    void join();
     void join_if();
      void detach();
      void suspend();
   void unsuspend()
    void kill();
  void resume();
    void resume_if();
 
   template<typename Fn, typename... Args, std::enable_if_t<!std::is_bind_expression_v<Fn>,int> = 0>
   void resume_with(Fn&& func, Args&&... args);
  
   template<typename Fn>
   void resume_with(Fn&& func);
      void swap(fiber& other) noexcept;
   
   static void sort() noexcept;
   static const cvars& const_get_vars() noexcept;
   bool joinable() const noexcept;
   bool is_main() const noexcept;
   bool is_detached() const noexcept;
   bool is_suspended() const noexcept;
   bool is_joinonexit() const noexcept;
   bool is_dispatched() const noexcept;
   explicit operator bool() const noexcept;
   bool operator! () const noexcept;
   const char *name(const char *what=nullptr) noexcept ;
   int order(int ord=99) noexcept;
   fiber_id get_id() const noexcept;
   fiber_id get_pid() const noexcept;
