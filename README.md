// dummyProject.js
// Long dummy Node.js code for testing/documentation purposes

// Import modules
import fs from 'fs';
import path from 'path';
import axios from 'axios';

// Utility functions
function generateRandomString(length) {
    const chars = 'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789';
    let result = '';
    for (let i = 0; i < length; i++) {
        result += chars.charAt(Math.floor(Math.random() * chars.length));
    }
    return result;
}

function delay(ms) {
    return new Promise(resolve => setTimeout(resolve, ms));
}

// Class to represent a simple Task
class Task {
    constructor(name, priority = 1) {
        this.name = name;
        this.priority = priority;
        this.completed = false;
    }

    complete() {
        this.completed = true;
        console.log(`Task "${this.name}" completed.`);
    }

    info() {
        return `Task: ${this.name}, Priority: ${this.priority}, Completed: ${this.completed}`;
    }
}

// Async function to simulate API calls
async function fetchData(url) {
    try {
        const response = await axios.get(url);
        console.log(`Fetched data from ${url}, length: ${response.data.length}`);
        return response.data;
    } catch (err) {
        console.error(`Error fetching data from ${url}:`, err.message);
    }
}

// Function to generate a report file
function generateReport(tasks) {
    const content = tasks.map(task => task.info()).join('\n');
    const filePath = path.join(__dirname, 'report.txt');
    fs.writeFileSync(filePath, content);
    console.log(`Report generated at ${filePath}`);
}

// Main workflow
async function mainWorkflow() {
    console.log('Starting dummy workflow...');

    const tasks = [
        new Task('Initialize project', 1),
        new Task('Load configuration', 2),
        new Task('Fetch external data', 3),
        new Task('Process data', 2),
        new Task('Generate report', 1)
    ];

    for (const task of tasks) {
        console.log(`Executing task: ${task.name}`);
        await delay(500); // simulate work
        if (task.name === 'Fetch external data') {
            await fetchData('https://jsonplaceholder.typicode.com/posts');
        }
        task.complete();
    }

    generateReport(tasks);

    console.log('Dummy workflow completed.');
}

// Extra helper function
function summarizeTasks(tasks) {
    return tasks.map(task => ({
        name: task.name,
        completed: task.completed
    }));
}

// Run the main workflow
mainWorkflow();

// Export for testing
export { Task, fetchData, generateReport, summarizeTasks };
